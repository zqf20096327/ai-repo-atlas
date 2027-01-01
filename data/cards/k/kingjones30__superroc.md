# kingjones30/superroc

⭐ 38 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kingjones30/superroc) · [官网](https://kingjones30.github.io/superroc/) · 个人维护

**面向 AMD Strix Halo 的 LLM 推理引擎：本地运行 GGUF/ROCmFP4 模型**

面向 AMD Ryzen AI Max+ 395（Radeon 8060S GPU，gfx1151，最高 128GB 统一内存）的 LLM 推理引擎，通过 OpenAI 与 Anthropic 兼容的 API 服务器服务 GGUF 模型（含 4-bit ROCmFP4 构建）。关键机制包括 MTP/DSpark/DFlash2 投机解码草稿、可从任意早期对话状态恢复的 prompt cache、ROCmFP4/ROCmFPX 量化张量类型，以及独立的 superroc-quant 量化器。也可作为 AMD Lemonade 的后端接入，未支持的模型回退到 Lemonade 自带的 llama.cpp；另提供其他 RDNA 3/3.5/4 GPU 的预览构建。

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

- OpenAI 与 Anthropic 兼容的 API 服务器
- MTP/DSpark/DFlash2 投机解码与 prompt cache 快照
- ROCmFP4/ROCmFPX 4-bit 量化张量类型与 superroc-quant 独立量化器
- 多模型家族支持（Qwen、Ling、LFM2.5、Flint 等）及各模型原生格式的工具调用

## 适用场景

- 在 Strix Halo 机器上本地部署并服务大参数 GGUF 模型
- 为现有 OpenAI/Anthropic 客户端提供本地推理后端
- 对自有模型做 ROCmFP4 量化后在 AMD GPU 上推理
- 作为 Lemonade 后端替代其默认 llama.cpp 运行指定模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: Super Roc is an LLM inference engine for AMD Strix Halo: Ryzen AI Max+ 395 systems with the Radeon 8060S GPU (`gfx1
> L19: and up to 128 GB of unified memory. It serves GGUF models, including 4-bit ROCmFP4 builds, through an OpenAI- and
> L24: Super Roc is its own engine project. Issues, pull requests and forks are welcome.

## 星数曲线

```mermaid
xychart-beta
    title "kingjones30/superroc 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 41
    line [6, 7, 10, 11, 26, 28, 29, 32, 36, 37, 38]
```

2026-12-03 6 → 2027-01-01 38（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1ea64313c757` · [字段定义](../../DATASET.md)*
