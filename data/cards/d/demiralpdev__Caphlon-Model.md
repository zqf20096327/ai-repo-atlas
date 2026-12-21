# demiralpdev/Caphlon-Model

⭐ 23 · HTML · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/demiralpdev/Caphlon-Model) · [官网](https://caphlon.dev) · 个人维护 · 中文 README

**6 GB VRAM/8 GB RAM 本地运行 Qwen 3.8 27B 的极小 GGUF 模型**

开源权重模型家族：基于 Qwen 3.8 27B，通过词表剪枝、层间 FFN 宽度剪枝与超块三值量化（PTQ1_SB，1.65 bpw）压缩出两个 GGUF 构建——Caphlon-2（4.52 GiB，需配套补丁版 llama.cpp 运行时）与 Caphlon-1（6.87 GiB，原生 llama.cpp 可跑）。仓库附带 CUDA/Metal/AVX2/NEON 内核补丁、ITI 校准向量、构建与启动脚本，并给出 GPQA-Diamond、Halu-270、HumanEval 等基准数字。面向想在低配 GPU、Apple Silicon 或纯 CPU 上本地推理 27B 级模型的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Caphlon-2：4.52 GiB、1.65 bpw 超块三值格式，保留全部 64 层
- 可在 6 GB VRAM GPU、8 GB 统一内存 Apple Silicon 或纯 CPU 运行
- 附带 PrismML llama.cpp 补丁（CUDA/Metal/AVX2/NEON）与 ITI 校准文件
- 提供 Ollama 一条命令运行（ollama run univerisr/caphlon）

## 适用场景

- 在 6 GB 显存显卡或 8 GB 内存笔记本上本地推理 27B 模型
- 在 Apple Silicon MacBook 上用 Metal 后端运行量化模型
- 对三值量化/层剪枝做后续本地推理与基准测试研究

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **The lightest Qwen 3.8 27B GGUF model family — `Caphlon-2` (`4.52 GiB` `PTQ1_SB`, all 64 layers via Ternary-Bonsai-
> L9: **Caphlon** is an open-weight model family engineered to produce the **lightest runnable builds of Qwen 3.8 27B** (*
> L63: To make **Caphlon-2** immediately useful for local inference, benchmarking, and further ternary research, we includ

## 星数曲线

```mermaid
xychart-beta
    title "demiralpdev/Caphlon-Model 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-21"]
    y-axis "stars" 18 --> 24
    line [19, 20, 22, 23, 23]
```

2026-11-22 19 → 2026-12-21 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6fbd7bb56706` · [字段定义](../../DATASET.md)*
