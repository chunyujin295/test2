# MoldAI Feedback 流通与落地机制

## 1. 概述

Feedback 是 MoldAI 双进程架构中的**核心 IPC 机制**。Engine 进程与 Task 子进程之间不直接通信，而是通过读写同一个 `JF_*.bin` 文件来交换任务的**状态、进度百分比和状态消息**。

### 1.1 Feedback 携带的信息

| 字段 | 类型 | 说明 |
|---|---|---|
| `Status` | `jobsta_e` | 作业状态码：PENDDING → RUNNING → COMPLETE / CANCLE / FAILURE |
| `Percent` | `float` | 进度百分比 (0.0 ~ 100.0) |
| `Msg` / `Msg2` | `string` | 状态描述消息 |
| `TaskRetVal` | `int` | 任务返回值，默认 -1 |

---

## 2. 数据结构层次

Feedback 在三层中分别有不同的表现形式：

```
┌──────────────────────────────────────────────────────────────┐
│                     业务层 (内存)                              │
│  JobFeedBack_s  (TaskProcess.h:1422)                         │
│  - Status / Percent / Msg / TaskRetVal                       │
│  - WriteToJson() / CreateFromJson()                          │
│  - WriteToBin() / LoadFeedbackBin()                          │
│  - save() / save_with_retry() / load() / load_with_retry()   │
└──────────────────────┬───────────────────────────────────────┘
                       │ 序列化 / 反序列化
┌──────────────────────▼───────────────────────────────────────┐
│                     磁盘层 (文件)                              │
│  FeedBackFile  (DataStruct.h:1731)                           │
│  - 魔数头: "FEED-FILE-3MO" (13字节)                           │
│  - FeedBackData: status / percent / taskRetVal / msg         │
│  - ByteCrypt XOR 0xAB 加密                                   │
│  - Serialize() / Deserialize()                               │
└──────────────────────┬───────────────────────────────────────┘
                       │ 嵌入
┌──────────────────────▼───────────────────────────────────────┐
│                     容器层 (Job 文件)                          │
│  TaskGraph_s::feedback  (TaskProcess.h:3545)                 │
│  JobFullInfo_s::tg::feedback  (TaskProcess.h:4724)           │
└──────────────────────────────────────────────────────────────┘
```

### 2.1 状态枚举定义

[Types.h:445](Include/Core/Types.h#L445)

```cpp
typedef enum _job_status_e {
    STATUS_PENDDING = 0,  // 等待处理
    STATUS_RUNNING  = 1,  // 运行中
    STATUS_COMPLETE = 2,  // 已完成
    STATUS_CANCLE   = 3,  // 已取消
    STATUS_FAILURE  = 4,  // 失败
    STATUS_NEW      = 5,  // 新建
    STATUS_UNKNOWN  = 6,  // 未知
} job_status_e, jobsta_e;
```

### 2.2 文件命名规范

[Types.h:72-78, 174-178](Include/Core/Types.h#L72)

| 宏 | 值 | 示例 |
|---|---|---|
| `FEEDBACK_PREFIX` | `"feedback_"` | 旧版 JSON 前缀 |
| `FEEDBACK_BIN_PREFIX` | `"JF_"` | Job Feedback 二进制前缀 |
| `MAKE_FEEDBAK_FILE(p,j)` | `<path>/feedback_<job>.json` | 旧版路径 |
| `MAKE_FEEDBAK_BIN_FILE(p,j)` | `<path>/JF_<job>.bin` | 当前 BIN 路径 |
| `MAKE_FEEDBAK_JSON_FILE(p,j)` | `<path>/JF_<job>.json` | JSON 路径 |

格式由 `JOB_FEEDBACK_USE_BIN` ([Types.h:37](Include/Core/Types.h#L37)) 控制，当前默认为 `true`，使用 BIN 格式。

---

## 3. 完整流通链路

### 3.1 阶段一：创建（GUI 层提交作业）

**入口**：[TaskCommandSet.cpp:23-63](Src/Core/TaskCommandSet.cpp#L23) / [ATTabWgt.cpp:56-112](Src/Gui/ATTabWgt.cpp#L56)

```
用户点击提交
  → 创建 JobFeedBack_s 对象
  → Status = STATUS_PENDDING
  → Percent = 0.0
  → Msg = 初始消息
  → feedback.save_with_retry(feedbackfile)
  → FeedBackFile::Serialize() 写入 <Project>/<Block>/JF_<job>.bin
```

此时磁盘上出现一个 `JF_<job>.bin` 文件，表示一个新作业等待 Engine 处理。

### 3.2 阶段二：Engine 接管

**入口**：[CallEngine.cpp:1322-1376](App/Engine/CallEngine.cpp#L1322)

```
Engine 轮询 Pending 目录
  → 发现新 Job 文件
  → 构造 feedback 文件路径 (MAKE_FEEDBAK_BIN_FILE)
  → LoadFeedbackFile() → FeedBackFile::Deserialize()
  → 设置 feadback.Status = STATUS_RUNNING
  → feadback.save_with_retry(feedback_file)
  → 启动 MoldAITask.exe 子进程（传入 Task 文件路径）
```

关键函数 `LoadFeedbackFile()` 位于 [CallEngine.cpp:657-748](App/Engine/CallEngine.cpp#L657)，支持 BIN 和 JSON 两种格式的读取，带重试机制。

### 3.3 阶段三：子进程执行（进度更新热路径）

**入口**：[MoldAITask.cpp:308-394](App/Task/MoldAITask.cpp#L308)

`cbProgress()` 是 Feedback 流通中调用最频繁的函数，在算法执行期间被反复回调：

```
算法执行循环
  → cbProgress(current_percent, message)
    → JobFeedBack_s feedback
    → feedback.load(current_feedback_file)        ← 读取当前文件
    → 检查 feedback.Status:
        ├─ STATUS_CANCLE  → 提前退出，终止算法
        ├─ STATUS_FAILURE → 提前退出，终止算法
        └─ 其他           → 继续执行
    → 更新 feedback.Percent, feedback.Msg
    → feedback.save_with_retry(current_feedback_file)  ← 写回文件
```

**取消信号传递**就是通过这个机制实现的：Engine 将文件中的 Status 改为 `CANCLE`，子进程在下一次 `cbProgress` 回调时读到后自行退出。

### 3.4 阶段四：取消操作（反向控制流）

**入口**：[TaskProcess.cpp:125-203](Src/Util/TaskProcess.cpp#L125) / [TaskCommandSet.cpp:262-460](Src/Core/TaskCommandSet.cpp#L262)

```
用户在 GUI 点击取消
  → DoCancelJob()
    → 构造 feedback 文件路径
    → feedback.load_with_retry(feedback_file)
    → feedback.Status = STATUS_CANCLE
    → feedback.save_with_retry(feedback_file)     ← 写入取消标志
    → 更新 Job 文件状态

子进程下一次 cbProgress() 回调
  → load() 读到 STATUS_CANCLE
  → 算法提前退出
  → 最终写入 STATUS_CANCLE 到 feedback 文件
```

### 3.5 阶段五：Engine 收尾（结果落盘）

**入口**：CallEngine.cpp（多处，行号约 1820-3705）

子进程退出后，Engine 进行善后处理：

```
子进程退出
  → Engine.LoadFeedbackFile(feedback_path)
    → FeedBackFile::Deserialize()
    → 提取 Status / Percent / TaskRetVal / Msg
  → 写入 jobinfo.tg.feedback                       ← 同步到 Job 内存结构
  → 根据 Status 将 Job 文件移动到对应目录:
      ├─ STATUS_COMPLETE → Completed/ 目录
      ├─ STATUS_CANCLE   → Cancelled/ 目录
      └─ STATUS_FAILURE  → Failed/ 目录
  → 保存 Job 文件
```

### 3.6 阶段六：UI 消费（状态展示）

**入口**：[ATTabWgt.cpp:638-889](Src/Gui/ATTabWgt.cpp#L638) / [BlockWgt.cpp:6649-9351](Src/Gui/BlockWgt.cpp#L6649)

```
GUI 定时刷新 / 用户切换页面
  → 构造 feedback 文件路径
  → feedback.load(feedbackfile) / feedback.load_with_retry(feedbackfile)
  → 读取 feedback.Status:
      ├─ COMPLETE → 绿色完成图标
      ├─ RUNNING  → 蓝色进度动画 + Percent 进度条
      ├─ CANCLE   → 灰色取消图标
      ├─ FAILURE  → 红色失败图标
      └─ PENDDING → 灰色等待图标
  → 读取 feedback.Percent → 更新进度条
```

AT 作业走 `GetJobStatus()` / `GetJobStagesStatus()`（[ATTabWgt.cpp:157-363](Src/Gui/ATTabWgt.cpp#L157)），支持**分阶段状态**展示。Block/瓦片作业走 `BlockWgt` 的 tile 遍历，按 tile 级别汇总。

---

## 4. 并发安全设计

由于 Engine 和 Task 子进程可能同时读写同一个 Feedback 文件，系统采用以下机制保证安全：

### 4.1 锁文件

`save_with_retry()` ([TaskProcess.h:1921](Include/Util/TaskProcess.h#L1921)) 和 `load_with_retry()` ([TaskProcess.h:1663](Include/Util/TaskProcess.h#L1663)) 在读写前会创建 `<feedback_path>.lock` 文件，使用 `FopenDenyWriteLockUtf8()` 获取排他锁。

### 4.2 重试机制

读写失败时最多重试 3 次，每次重试前 `sleep(1)` 等待锁释放。

### 4.3 数据加密

磁盘上的 BIN 文件使用 `ByteCrypt` 进行 XOR 0xAB 简单加密（[DataStruct.h:1695](Include/Core/DataStruct.h#L1695)），防止直接文本读取篡改。

---

## 5. 完整流程图

```
                    GUI (用户界面)
                       │
          ┌────────────┼────────────┐
          │ 提交作业     │            │ 取消作业
          ▼             │            ▼
    ┌──────────┐        │      ┌──────────┐
    │ 创建      │        │      │ 写入      │
    │ PENDDING  │        │      │ CANCLE   │
    └─────┬─────┘        │      └─────┬─────┘
          │              │            │
          ▼              │            │
    ┌──────────┐         │            │
    │ JF_*.bin │◄────────┼────────────┘
    │ (磁盘)    │         │
    └─────┬─────┘         │
          │              │
    ┌─────▼──────────────────────┐
    │        Engine (调度引擎)     │
    │                            │
    │  ① 读取 feedback           │
    │  ② Status = RUNNING        │
    │  ③ save() 写回文件          │
    │  ④ 启动 Task 子进程         │
    │  ⑤ 等待子进程退出           │
    │  ⑥ 读 feedback → Job 文件  │
    └────────────┬───────────────┘
                 │
    ┌────────────▼───────────────┐
    │      Task (算法执行器)      │
    │                            │
    │  cbProgress() 循环:         │
    │    load() ← 读文件          │
    │    检查 CANCLE/FAILURE      │
    │    更新 Percent/Msg         │
    │    save() → 写文件           │
    │                            │
    │  最终:                      │
    │    加 .lock 锁               │
    │    写入 COMPLETE/CANCLE     │
    └────────────────────────────┘
                 │
    ┌────────────▼───────────────┐
    │       GUI 定时刷新          │
    │                            │
    │  load(feedbackfile)        │
    │  Status → 图标状态          │
    │  Percent → 进度条           │
    └────────────────────────────┘
```

---

## 6. 关键文件索引

| 文件 | 角色 |
|---|---|
| [Include/Core/Types.h](Include/Core/Types.h) | `JOB_FEEDBACK_USE_BIN` 开关、文件名宏、`jobsta_e` 枚举 |
| [Include/Util/TaskProcess.h](Include/Util/TaskProcess.h) | `JobFeedBack_s` 业务层结构，含所有 load/save/convert 方法 |
| [Include/Core/DataStruct.h](Include/Core/DataStruct.h) | `FeedBackData` / `FeedBackFile` 磁盘 BIN 格式定义 |
| [Src/Core/TaskCommandSet.cpp](Src/Core/TaskCommandSet.cpp) | AT 作业初始 Feedback 创建、`DoCancelJob()` |
| [Src/Gui/ATTabWgt.cpp](Src/Gui/ATTabWgt.cpp) | AT GUI 层 Feedback 创建、阶段状态计算、展示 |
| [App/Engine/CallEngine.cpp](App/Engine/CallEngine.cpp) | Engine 核心调度：`LoadFeedbackFile()`、状态切换、善后 |
| [App/Task/MoldAITask.cpp](App/Task/MoldAITask.cpp) | 子进程 `cbProgress()` 回调、最终结果写入 |
| [Src/Util/TaskProcess.cpp](Src/Util/TaskProcess.cpp) | `cancelPendingJob()` / `cancelRunningJob()` |
| [Src/Core/ReconstructionCommandSet.cpp](Src/Core/ReconstructionCommandSet.cpp) | 重建作业的 Feedback 文件路径生成 |
| [Src/Gui/BlockWgt.cpp](Src/Gui/BlockWgt.cpp) | Block/瓦片 UI 状态与进度展示 |
| [Src/Core/BlockObject.cpp](Src/Core/BlockObject.cpp) | Block 级 Feedback 读取 |
| [Src/Core/ProjectObject.cpp](Src/Core/ProjectObject.cpp) | 作业迁移/恢复时的 Feedback 路径构建 |
