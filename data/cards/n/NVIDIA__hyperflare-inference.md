# NVIDIA/hyperflare-inference

⭐ 963 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/hyperflare-inference) · 组织维护

**面向 NVIDIA SM120/121 工作站的本地推理服务器**

面向 NVIDIA SM120/SM121 GPU（含 DGX Spark 等紧凑系统）的本地推理服务器，场景为长对话、coding agent 与反复工具调用。构建期用 PyTorch、Transformers 与 FlashInfer/b12x 加载模型、调优内核并捕获 CUDA 图，生成 Rust 运行时 Helios 无 Python 服务的运行核心；会话状态（含 recurrent state 与 KV cache）被整体规划以支持复用、分支与恢复。定位为研究原型，收集早期反馈，非生产级推理引擎的替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 构建期用 PyTorch 生态编译并捕获 CUDA 图，服务期由 Rust 运行时无 Python 交付
- 显式规划会话状态（含 recurrent state 与 KV cache），支持复用、分支与恢复
- 模型 recipe 与运行时分层，官方 recipe 位于独立仓库 hyperflare-recipes
- 限定 NVIDIA SM120/SM121 硬件与所选模型的聚焦服务契约

## 适用场景

- 在 DGX Spark 等本地工作站上为 coding agent 提供推理服务
- 长对话与反复工具调用场景下的本地模型部署
- 在硬件与模型覆盖匹配时作为本地推理的专用选项

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Hyperflare is a local inference server for NVIDIA SM120/SM121 GPUs, built for
> L18:  Helios, the Rust runtime, serves that core without Python. Compilation and

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/hyperflare-inference 星数(近 22 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 785 --> 974
    line [801, 800, 803, 807, 812, 815, 821, 823, 827, 829, 843, 853, 888, 900, 907, 927, 931, 940, 947, 953, 959, 959]
```

2026-11-11 801 → 2026-12-08 959（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `19391dc4e3dc` · [字段定义](../../DATASET.md)*
