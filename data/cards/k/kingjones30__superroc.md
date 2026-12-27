# kingjones30/superroc

⭐ 32 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kingjones30/superroc) · [官网](https://kingjones30.github.io/superroc/) · 个人维护

**面向 AMD Strix Halo 的 LLM 推理引擎，提供 OpenAI/Anthropic 兼容服务**

Super Roc 是针对 AMD Strix Halo（Ryzen AI Max+ 395，gfx1151 GPU，最高 128 GB 统一内存）的 LLM 推理引擎。它以 GGUF 格式服务模型，包括 4-bit ROCmFP4 构建，通过 OpenAI 和 Anthropic 兼容的服务器输出；提供 MTP 与 DSpark/DFlash2 投机解码、可从任意早期对话状态恢复的 prompt cache、原生格式的工具调用，以及独立的 GGUF 量化器 superroc-quant。可作为 AMD Lemonade 的 drop-in 后端，运行不支持的模型时保留 Lemonade 自带 llama.cpp。目标用户是在该硬件上本地部署和推理大模型的用户。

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

- 服务 GGUF 模型，含 4-bit ROCmFP4/ROCmFPX 张量类型与配套内核
- MTP、DSpark、DFlash2 投机解码与 prompt-cache 快照
- OpenAI 与 Anthropic 兼容服务器，支持各模型原生格式工具调用
- 独立 GGUF 量化器 superroc-quant 与多种量化配方

## 适用场景

- 在 Strix Halo 机器上本地推理 GGUF 量化模型
- 通过 OpenAI/Anthropic 兼容 API 接入本地模型
- 作为 Lemonade 后端加速模型服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: Super Roc is an LLM inference engine for AMD Strix Halo: Ryzen AI Max+ 395 systems with the Radeon 8060S GPU (`gfx1
> L19: and up to 128 GB of unified memory. It serves GGUF models, including 4-bit ROCmFP4 builds, through an OpenAI- and
> L24: Super Roc is its own engine project. Issues, pull requests and forks are welcome.

## 星数曲线

```mermaid
xychart-beta
    title "kingjones30/superroc 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3 --> 34
    line [5, 6, 7, 10, 11, 26, 28, 29, 32, 32]
```

2026-11-28 5 → 2026-12-27 32（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4711b2d7d305` · [字段定义](../../DATASET.md)*
