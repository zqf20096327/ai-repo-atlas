# NVIDIA/hyperflare-inference

⭐ 1,050 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/NVIDIA/hyperflare-inference) · 组织维护

**面向 NVIDIA 消费/工作站 GPU 的本地推理服务器**

Hyperflare 是针对 NVIDIA SM103/SM120/SM121 GPU 的本地推理服务器，面向长对话、编码 agent 与重复工具调用场景，目标是让工作站与 DGX Spark 类紧凑系统的内存、带宽和算力得到更充分利用。架构上在构建期使用 PyTorch、Transformers 与 FlashInfer/b12x 加载模型、编译前向并捕获 CUDA graphs，再由 Rust 运行时 Helios 在无 Python 环境下提供推理服务；会话状态（含 recurrent state 与 KV cache）被显式规划以支持复用、分支与恢复。项目自述为研究原型，通过 Apache 2.0 开源以收集早期反馈。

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

- 构建期用 PyTorch 生态准备模型，服务期由 Rust 运行时无 Python 提供
- 显式规划会话状态（KV cache 与 recurrent state），支持复用、分支与恢复
- 针对 SM103/SM120/SM121 GPU 的定点硬件与内核栈
- 提供 CLI runner 与模型配方仓库（hyperflare-recipes）

## 适用场景

- 在 DGX Spark 等本地设备上服务选定模型
- 为编码 agent 提供长对话与频繁工具调用的本地推理
- Windows 本地开发与预编译模型核心的服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Hyperflare is a local inference server for NVIDIA SM103/SM120/SM121 GPUs, built for
> L19: - **Embrace the standard PyTorch ecosystem at build time; serve from Rust.**
> L22:  Helios, the Rust runtime, serves that core without Python. Compilation and

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/hyperflare-inference 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 805 --> 1072
    line [827, 829, 843, 853, 888, 900, 907, 927, 931, 940, 947, 953, 959, 963, 973, 978, 981, 986, 987, 994, 1012, 1024, 1034, 1036, 1039, 1050]
```

2026-11-23 827 → 2026-12-22 1,050（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9f33ca9242e4` · [字段定义](../../DATASET.md)*
