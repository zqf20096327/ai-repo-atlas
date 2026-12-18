# intel/auto-round

⭐ 1,727 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/intel/auto-round) · 组织维护

**面向 LLM/VLM 的训练后量化工具包，产出低比特量化模型**

AutoRound 是 Intel 维护的训练后量化（PTQ）工具包，面向大语言模型与视觉语言模型，支持 SignRoundV1/V2 等低比特与自适应比特算法及 WNA16、MXFP4、NVFP4、FP8 等数据类型，可导出 AutoRound、AutoAWQ、AutoGPTQ、GGUF 格式。提供 CLI 与 Python API、5 种预设 recipe（best/light/opt-rtn/rtn 等）、混合比特方案生成与 10+ 运行后端集成。可通过 pip 安装或源码构建，单 GPU 约 10 分钟量化 7B 模型。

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

- 支持 SignRoundV1/V2、AWQ、RTN 等多种量化算法及算法组合
- 导出 AutoRound、AutoAWQ、AutoGPTQ、GGUF 多种格式
- 集成 Transformers、vLLM、SGLang，支持 10+ 运行后端
- 提供 5 种预设 recipe 与 AutoScheme 混合比特方案生成

## 适用场景

- 把 LLM/VLM 量化为 W4A16、W2A16、MXFP4 等低比特格式用于部署
- 导出 GGUF 格式模型供本地推理
- 生成混合比特量化方案以平衡精度与体积
- 在 Intel CPU/GPU、Gaudi 或 NVIDIA GPU 上量化模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: AutoRound is an easy-to-use post-training quantization toolkit for Large Language Models (LLMs) and Vision-Language
> L23: It integrates with popular ecosystems including Transformers, vLLM, and SGLang, and supports deployment across Inte
> L69: Seamlessly works with **Transformers, vLLM, SGLang** and more.

## 星数曲线

```mermaid
xychart-beta
    title "intel/auto-round 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1703 --> 1728
    line [1707, 1706, 1705, 1706, 1705, 1706, 1708, 1709, 1710, 1712, 1714, 1715, 1717, 1718, 1719, 1720, 1721, 1723, 1724, 1725, 1726]
```

2026-11-19 1,707 → 2026-12-18 1,726（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2b1d23ca51d6` · [字段定义](../../DATASET.md)*
