# kibae/pg_onnx

⭐ 63 · C++ · MIT · 推送 2026-11-26 · [GitHub](https://github.com/kibae/pg_onnx) · 个人维护

**PostgreSQL 扩展：在库内对 ONNX 模型执行 ML 推理**

将 ONNX Runtime 集成进 PostgreSQL 的扩展：以 SQL 函数导入/管理 ONNX 模型文件、创建与执行推理会话，直接在数据库内用数据完成 ML 推理。架构上以后台 worker 运行 onnxruntime-server，避免每个客户端连接进程各自加载推理引擎导致内存耗尽，每个 ONNX 文件复用会话。支持 Ubuntu/macOS、PostgreSQL 13-18，可选 CUDA 12.x/13.x 与 cuDNN 支持英伟达 GPU，支持 onnxruntime-extensions 自定义算子，并给出配合 BEFORE INSERT 触发器写入推理结果的用法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQL 函数导入 ONNX 模型并执行推理（import/session/execute 系列）
- onnxruntime-server 后台 worker 复用会话，避免多进程内存耗尽
- 可选 CUDA 12.x/13.x + cuDNN 9.x 的 GPU 支持
- 支持 onnxruntime-extensions 自定义算子库

## 适用场景

- 数据入库时通过触发器自动写入模型推理结果列
- 在数据库内对表数据直接执行 ML 模型推理
- 需要 GPU 推理但不想为每个连接进程加载模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: - **ONNX Runtime integrated with PostgreSQL. Perform ML inference with data in your database.**
> L9:  run out of memory. pg_onnx runs **onnxruntime-server** as a background
> L49: - ONNX Runtime

## 星数曲线

```mermaid
xychart-beta
    title "kibae/pg_onnx 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-11-06 63 → 2026-12-06 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `12c58c435b9b` · [字段定义](../../DATASET.md)*
