# NVIDIA/hyperflare-inference

⭐ 973 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/NVIDIA/hyperflare-inference) · 组织维护

**面向 NVIDIA SM103/SM120/SM121 GPU 的本地推理服务器**

Hyperflare 是运行于 NVIDIA SM103/SM120/SM121 GPU（如 DGX Spark 等工作站）的本地推理服务器，面向长对话、编码 agent 与重复工具调用场景。构建阶段用 PyTorch/Transformers/FlashInfer 加载模型、编译前向并捕获 CUDA 图，生成无 Python 的 Rust 运行时（Helios）核心进行服务；将对话状态与 KV 缓存整体显式管理。README 明确声明为研究原型，模型配方存放于独立仓库 hyperflare-recipes。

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

- 构建时用 PyTorch 生态编译并捕获 CUDA 图，服务阶段由 Rust 运行时（Helios）完成、不含 Python
- 面向 SM103/SM120/SM121 GPU 与 DGX Spark 类紧凑系统
- 对话状态（含循环状态与 KV 缓存）作为整体管理，支持复用、分支与恢复
- 模型配方与 b12x 组件位于独立仓库 local-inference-lab/hyperflare-recipes

## 适用场景

- 在 DGX Spark 等本地设备上服务选定的模型
- 为编码 agent 与长对话负载提供本地推理服务
- 在本地进行无需 Python 运行时的模型服务实验

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Hyperflare is a local inference server for NVIDIA SM103/SM120/SM121 GPUs, built for
> L15: - **Embrace the standard PyTorch ecosystem at build time; serve from Rust.**
> L18:  Helios, the Rust runtime, serves that core without Python. Compilation and

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/hyperflare-inference 星数(近 23 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 783 --> 990
    line [801, 800, 803, 807, 812, 815, 821, 823, 827, 829, 843, 853, 888, 900, 907, 927, 931, 940, 947, 953, 959, 963, 973]
```

2026-11-11 801 → 2026-12-10 973（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9e62f7609ee0` · [字段定义](../../DATASET.md)*
