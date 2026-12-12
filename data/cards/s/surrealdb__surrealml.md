# surrealdb/surrealml

⭐ 120 · Rust · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/surrealdb/surrealml) · [官网](https://surrealdb.com) · 组织维护

**在 Rust/Python 与 SurrealDB 中存储和运行 ML 模型的库**

SurrealML 提供 .surml 格式，将训练好的 PyTorch、TensorFlow、SKLearn 模型连同元数据存储，可在 Python 或 Rust 客户端运行，也可上传到 SurrealDB 服务器端执行。架构上 core 模块（Rust）负责模型文件的存储与执行并编译进 SurrealDB 服务器，c-wrapper 生成动态 C 库供 Python、TypeScript 等客户端链接，客户端安装脚本从仓库 releases 下载预编译动态库。注意：SurrealML 已在 SurrealDB 4.0 中移除，本仓库已弃用，3.x 及更早版本的服务器仍可运行 .surml 模型，4.0 起需改用 extensions。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .surml 格式存储模型及元数据，支持 PyTorch、TensorFlow、SKLearn
- 模型可在 Python/Rust 客户端运行，也可上传至 SurrealDB 服务器执行
- core（Rust）与 c-wrapper 动态 C 库使服务器与客户端共用同一执行代码
- 客户端通过 releases 中的预编译动态库链接安装

## 适用场景

- 把训练好的模型部署到 SurrealDB 服务器端运行
- 在 Python 与 Rust 客户端中以同一格式加载和执行模型
- 维护仍在 SurrealDB 3.x 上运行 .surml 模型的既有系统

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: This package is for storing machine learning models with meta data in Rust so they can be used on the SurrealDB serv
> L10: SurrealML is a feature that allows you to store trained machine learning models in a special format called 'surml'.
> L18: We can see that the `core` module is the Rust module that houses the ML model file storage and execution of models.

## 星数曲线

```mermaid
xychart-beta
    title "surrealdb/surrealml 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 119 --> 121
    line [120, 120]
```

2026-11-13 120 → 2026-12-12 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f7888e301da3` · [字段定义](../../DATASET.md)*
