# intel/auto-round

⭐ 1,723 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/intel/auto-round) · 组织维护

**面向 LLM/VLM 开发者的低比特训练后量化工具包**

AutoRound 是针对大语言模型与视觉语言模型的训练后量化（PTQ）工具包，核心算法为 SignRoundV1/V2，支持 WNA16、MXFP4、NVFP4、FP8 等数据类型及 GGUF 导出格式，提供 auto-round-best/light/opt-rtn/rtn 多种配方与 AutoScheme 混合比特方案生成。CLI 与 Python API 双入口，7B 模型单卡约 10 分钟完成量化。已集成进 Transformers、vLLM、SGLang，支持 Intel CPU/XPU、Gaudi 与 NVIDIA GPU 部署。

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

- SignRoundV1/V2 量化算法与 AutoScheme 混合比特方案生成
- 支持 AutoRound、AutoAWQ、AutoGPTQ、GGUF 多格式导出
- 已集成进 Transformers、vLLM、SGLang 生态
- 支持 10+ 视觉语言模型量化与 10+ 运行时后端

## 适用场景

- 将 LLM/VLM 量化到 2-4 比特以降低部署成本
- 为 vLLM/SGLang/Transformers 推理生成量化模型
- 导出 GGUF 格式用于本地推理
- 在 Intel CPU/XPU、Gaudi 或 NVIDIA GPU 上部署量化模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: AutoRound is an easy-to-use post-training quantization toolkit for Large Language Models (LLMs) and Vision-Language
> L23: It integrates with popular ecosystems including Transformers, vLLM, and SGLang, and supports deployment across Inte
> L47: * [2026/06] **Community adoption update.** AutoRound is now fully integrated into vLLM-Omni *vLLM blog*, following 

## 星数曲线

```mermaid
xychart-beta
    title "intel/auto-round 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1703 --> 1724
    line [1704, 1706, 1707, 1706, 1705, 1706, 1705, 1706, 1708, 1709, 1710, 1712, 1714, 1715, 1717, 1718, 1719, 1720, 1721, 1723, 1723]
```

2026-11-15 1,704 → 2026-12-14 1,723（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `26ea228f5c0b` · [字段定义](../../DATASET.md)*
