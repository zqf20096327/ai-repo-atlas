# NVIDIA/hyperflare-inference

⭐ 1,153 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/hyperflare-inference) · 组织维护

**面向 NVIDIA 消费级 GPU 的本地推理服务器**

NVIDIA Hyperflare 是针对 SM103/SM120/SM121 GPU 的本地推理服务器，面向长对话、编码代理与反复工具调用场景。构建期使用 PyTorch、Transformers、FlashInfer/b12x 加载模型、调优内核、编译前向并捕获 CUDA 图，生成无 Python 依赖的 Rust 运行时（Helios）内核用于服务。限制：仅覆盖选定模型与本地工作负载，README 明确说明不是 vLLM 等生产推理引擎的替代品。代码以 Apache 2.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 构建期基于 PyTorch 生态，服务期由 Rust 运行时 Helios 承载、无需 Python
- 显式管理会话状态（含循环状态与 KV 缓存），支持重用、分支与恢复
- 模型配方（recipes）与可复用组件放在 local-inference-lab/hyperflare-recipes 仓库

## 适用场景

- 在工作站或 DGX Spark 等紧凑系统上运行本地模型服务
- 为编码代理和工具调用提供长对话推理服务
- 通过 Orbit 管理的单机或集群部署已准备好的模型内核

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: NVIDIA Hyperflare is a local inference server for NVIDIA SM103/SM120/SM121 GPUs,
> L16: - **Embrace the standard PyTorch ecosystem at build time; serve from Rust.**
> L19:  Helios, the Rust runtime, serves that core without Python. Compilation and

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/hyperflare-inference 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 909 --> 1175
    line [931, 940, 947, 953, 959, 963, 973, 978, 981, 986, 987, 994, 1012, 1024, 1034, 1036, 1039, 1050, 1069, 1089, 1096, 1101, 1104, 1108, 1133, 1153, 1153]
```

2026-12-03 931 → 2027-01-02 1,153（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `26a6d29f4125` · [字段定义](../../DATASET.md)*
