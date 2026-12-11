# intel/auto-round

⭐ 1,720 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/intel/auto-round) · 组织维护 · 中文 README

**面向 LLM/VLM 的训练后量化工具包**

AutoRound 是 Intel 维护的针对大语言模型与视觉语言模型的训练后量化工具包，核心算法为 SignRoundV1/V2，通过优化 rounding 值在低比特位保持精度。支持 WNA16、MXFP4、NVFP4、FP8 等数据类型与 GGUF 格式导出，提供 auto-round-best/light/opt-rtn/rtn 多种量化配方，并可通过算法组合（AWQ、QuaRot 等）提升精度。提供 CLI 与 Python API，支持 ModelScope 下载模型，量化结果可部署于 Transformers、vLLM、SGLang 生态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SignRoundV1/V2 低比特量化算法，支持 2-4 bit 及混合精度方案
- 导出 AutoRound/AutoAWQ/AutoGPTQ/GGUF 多种格式
- 与 Transformers、vLLM、SGLang 生态集成
- CLI 与 Python API 双入口，支持多 GPU 量化与多校准数据集

## 适用场景

- 将 7B 模型量化为 INT4/GGUF 以便本地或服务端部署
- 对视觉语言模型做低比特量化
- 用 AutoScheme 生成混合比特精度配方
- 在 Intel CPU/XPU、Gaudi 或 NVIDIA GPU 上部署量化模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: AutoRound is an easy-to-use post-training quantization toolkit for Large Language Models (LLMs) and Vision-Language
> L23: It integrates with popular ecosystems including Transformers, vLLM, and SGLang, and supports deployment across Inte

## 星数曲线

```mermaid
xychart-beta
    title "intel/auto-round 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1701 --> 1721
    line [1702, 1703, 1704, 1706, 1707, 1706, 1705, 1706, 1705, 1706, 1708, 1709, 1710, 1712, 1714, 1715, 1717, 1718, 1719, 1720, 1720]
```

2026-11-12 1,702 → 2026-12-11 1,720（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `77fa67081050` · [字段定义](../../DATASET.md)*
