# Task_Info 数据结构分析

## 概述

`Task_Info` 是 `BlockObject` 的嵌套结构体（定义在 [Include/Core/BlockObject.h:81-151](../Include/Core/BlockObject.h#L81-L151)），作为 `BlockObject::block_info_` 成员存在。它是一个**块的运行时任务元数据容器**——存储"任务是什么、做完了没、结果在哪"，但不包含实际计算结果（点云、位姿等属于 `ATData` 的职责）。

它与 [TaskInfo.h](../Include/Core/TaskInfo.h) 中的 `task_info_s` 是不同结构体：后者是独立的任务定义，用于序列化任务参数到文件并传递给外部进程。

## 生命周期

```
BlockObject::Init()          → 写入 blockId, blockString
        ↓
ProjectObject::AddBlock()    → 写入 Block_XML, Tiepoints, statisticinfo_, isFinished
        ↓
AT 任务提交 (ATTabWgt)        → 写入 job_, at_options, debug_level_ 等（写入最密集的时刻）
        ↓
BlockObject::Save()          → Task_Info 序列化到 block_info.json / block_info.bin
        ↓
BlockObject::Load()          → 反序列化还原
        ↓
UpdateCompleteATFile()       → 写入 isFinished, ATTotalTime, stageTotalTime
        ↓
UI 各处读取                  → blockString, statisticinfo_, isFinished 等用于展示和控制
```

## 字段分类

### 始终有值（创建即填充）

| 字段 | 说明 |
|------|------|
| `blockId` | 块 ID |
| `blockString` | 块显示名 |
| `Block_XML` | 块数据文件路径 |
| `Tiepoints` | 连接点文件路径 |
| `projectfile_` | 所属工程文件路径 |
| `isFinished` | 空三是否完成 |
| `isSaved` | 脏标记 |
| `at_options` | 空三参数（默认值） |

### 条件性有值

| 字段 | 何时填充 |
|------|----------|
| `job_` | 空三任务提交后 |
| `debug_level_`, `focal_length_` | 空三任务提交时 |
| `keyMaxImgNum`, `matchMaxImgNum` | 空三任务提交时 |
| `ATTotalTime`, `stageTotalTime` | 空三完成后 |
| `reconstructions_info_` | 提交重建后 |
| `reconstructionjobs_` | 创建生产作业后 |
| `btopredict_` | GCP 编辑后 |
| `atjson_`, `gcpjson_` | 从磁盘反序列化时恢复 |
| `hasatsetting`, `hasstatisinfo` | 从磁盘反序列化时根据数据存在性设置 |

### 从未使用（历史遗留）

| 字段 | 说明 |
|------|------|
| `blockName` | 始终为空，块名实存于 `BlockObject::name_` |
| `AT_XML` | 全代码库无读写 |
| `gdal_folder_` | 全代码库无读写 |
| `functionname_` | 无任何赋值 |
| `btiepoints_changed_` | 无任何赋值，始终为 false |
| `gotatseting` | 无任何赋值为 true 的地方（疑似 `hasatsetting` 的拼写遗留） |

## 角色定位

`Task_Info` 服务于三个层面：

1. **核心逻辑的状态判断**：`BlockObject.cpp` 内部依赖 `isFinished` 控制完成处理流程，依赖 `Block_XML`/`Tiepoints` 定位数据文件
2. **UI 展示**：`MoldAIWin.cpp`、`ATTabWgt.cpp`、`BlockWgt.cpp` 大量读取各字段驱动界面
3. **持久化中间状态**：通过 `WriteBlockInfoToJson`/`ReadBlockInfoJson` 序列化到磁盘，使程序重启后可恢复上次任务状态

## 设计问题

- **"大而全"容器**：不同类型任务只用部分字段，缺乏类型区分
- **多个历史遗留字段**：`blockName`、`AT_XML`、`gdal_folder_` 等从未使用但未清理
- **始终作为成员存在**：`Task_Info` 只作为 `BlockObject::block_info_` 存在，`SetTaskInfo()` 声明了但从未被调用（死代码）
- **局部使用方式**：代码中出现的局部 `BlockObject::Task_Info` 变量均为通过 `GetTaskInfo()` 的值拷贝，仅用于读取；修改通过 `GetTaskInfoMutual()` 返回引用原地操作
