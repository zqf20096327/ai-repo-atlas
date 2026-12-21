# Tencent-Hunyuan/Hy-MT2

⭐ 1,868 · Python · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/Tencent-Hunyuan/Hy-MT2) · 组织维护 · 中文 README

**腾讯开源的多语言翻译模型系列（1.8B/7B/30B-A3B，33 种语言）**

腾讯混元发布的"fast-thinking"多语言翻译模型系列，含 1.8B、7B、30B-A3B(MoE) 三个规格，支持 33 种语言互译并遵循翻译指令。README 给出 transformers/vLLM/SGLang/llama.cpp 四条推理部署路径及推荐采样参数，提供术语表、风格控制、结构化数据、分隔符保留等任务提示词模板，附带完整训练管线（全参/LoRA 微调、DeepSpeed、LLaMA-Factory）与 AngelSlim 量化工具；同时开源翻译指令遵循评测集 IFMTBench。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个规格模型均支持 33 种语言与多语言翻译指令遵循
- 提供术语/风格/个性化/结构化数据/分隔符保留等提示词模板
- AngelSlim 1.25-bit 量化将 1.8B 模型存储压缩至 440MB
- 提供全参/LoRA 微调训练管线与 IFMTBench 评测集

## 适用场景

- 在业务系统中部署多语言机器翻译
- 按术语表和风格要求定制翻译输出
- 对软件界面等结构化数据做选择性翻译
- 微调翻译模型以适配垂直领域

## 场景标签

 · 领域:自然语言处理/机器翻译

## 证据(README 行号)

> L16: Hy-MT2 is a family of “fast-thinking” multilingual translation models designed for complex real-world scenarios. It
> L66: ## Inference and Deployment

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hy-MT2 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 1781 --> 1877
    line [1789, 1790, 1796, 1797, 1798, 1801, 1804, 1806, 1805, 1808, 1809, 1810, 1809, 1861, 1862, 1864, 1866, 1867, 1868, 1869, 1868]
```

2026-11-22 1,789 → 2026-12-21 1,868（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `cdef30a65bcd` · [字段定义](../../DATASET.md)*
