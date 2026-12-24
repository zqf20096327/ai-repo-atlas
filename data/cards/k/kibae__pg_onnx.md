# kibae/pg_onnx

⭐ 63 · C++ · MIT · 推送 2026-12-09 · [GitHub](https://github.com/kibae/pg_onnx) · 个人维护

**让 PostgreSQL 直接执行 ONNX 模型推理的扩展**

将 ONNX Runtime 集成到 PostgreSQL 的扩展：以 SQL 函数导入 ONNX 模型文件、创建/销毁推理会话并执行推理，把数据库内数据的推理结果直接返回在查询中，可与触发器组合在数据写入时更新列。架构上以后台 worker 运行 onnxruntime-server，按 ONNX 文件创建与回收会话，避免每个客户端连接进程各自持有运行时导致内存耗尽。支持 onnxruntime-extensions 自定义算子，编译需 PostgreSQL>=13、ONNX Runtime、Boost、CMake，CUDA 为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供导入/管理模型与创建/执行会话的 SQL 函数集
- onnxruntime-server 作为后台 worker，按 ONNX 文件复用会话
- 支持触发器场景下用推理结果更新数据列
- 支持 onnxruntime-extensions 自定义算子加载

## 适用场景

- 在 SQL 查询中直接对表内数据执行 ONNX 模型推理
- 数据插入时通过触发器自动写入模型预测结果
- 在数据库侧管理多个 ONNX 模型的版本与会话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: - **ONNX Runtime integrated with PostgreSQL. Perform ML inference with data in your database.**
> L125: - Provides several functions for importing ONNX file and executing and managing it.
> L149: - Import an ONNX file and get the inference results.

## 星数曲线

```mermaid
xychart-beta
    title "kibae/pg_onnx 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-11-25 63 → 2026-12-24 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3ee1bcfae348` · [字段定义](../../DATASET.md)*
