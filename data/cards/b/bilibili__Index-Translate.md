# bilibili/Index-Translate

⭐ 2,277 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/bilibili/Index-Translate) · [官网](https://index-translate.bilibili.com) · 组织维护 · 中文 README

**面向开发者/研究者的多语言多模态翻译模型家族（文本/图像/语音）**

bilibili 发布的翻译模型家族，基于 Qwen3.5 构建，文本模型覆盖 150 种语言并支持术语、格式等翻译指令。含四个子系列：Index-Translate（文本与图像翻译）、Index-Echo（语音转字幕与克隆配音）、Index-Homura（音节控制配音）、Index-NativeLong（长文档翻译），以及整合文本/图像/ASR/语音翻译的 Omni 系列，提供 2B/9B/35B-A3B 权重、GGUF/FP8/NVFP4 量化版本与免费在线 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 语言文本翻译，支持术语/格式/内容保留类指令
- 原生视觉编码器的图像翻译，零 OCR 依赖
- Index-Echo 语音转字幕与保留说话人音色的克隆配音
- 提供 GGUF（llama.cpp）、FP8/NVFP4（vLLM）量化版本与 OpenAI 兼容免费 API

## 适用场景

- 对接 OpenAI 兼容 API 做零 GPU 的文本与图像翻译
- 用 llama.cpp 在本地运行量化权重做翻译
- 语音转字幕与跨语言配音工作流
- 整篇文档翻译并保持术语与人名一致

## 场景标签

`多模态` `语音识别` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L82: Index-Translate is a family of multilingual, multimodal translation models built on Qwen3.5. The text models cover 
> L84: - **Index-Translate (Text & Multimodal Vision)**: Covers 150 languages for text translation, with native support fo
> L16: > **New: Index-Translate-Omni 2B / 9B / 35BA3B** brings together text translation, image translation, Chinese/Engli

## 星数曲线

```mermaid
xychart-beta
    title "bilibili/Index-Translate 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1697 --> 2329
    line [1749, 1982, 2009, 2021, 2028, 2035, 2042, 2051, 2062, 2070, 2097, 2106, 2121, 2127, 2135, 2145, 2171, 2182, 2194, 2203, 2212, 2227, 2247, 2260, 2272, 2275, 2277]
```

2026-11-07 1,749 → 2026-12-07 2,277（+528）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `54ff54cd5037` · [字段定义](../../DATASET.md)*
