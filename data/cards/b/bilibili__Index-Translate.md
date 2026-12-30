# bilibili/Index-Translate

⭐ 2,371 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/bilibili/Index-Translate) · [官网](https://index-translate.bilibili.com) · 组织维护 · 中文 README

**bilibili 的多语言多模态翻译模型家族，覆盖文本/图像/语音翻译**

由 bilibili 发布的翻译模型家族，基于 Qwen3.5 构建，提供 2B / 9B / 35B-A3B 多种规模。文本模型覆盖 150 种语言并支持术语、格式、内容保留等翻译指令；家族还包括图像翻译（内置视觉编码器）、中英文语音识别与语音到文本翻译（Omni）、音节受控配音（Homura）和长文档翻译（NativeLong）。权重发布于 Hugging Face 与 ModelScope，提供 GGUF、FP8、NVFP4 量化版本，另提供免费在线 API（OpenAI 兼容）与在线 Demo。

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

- 文本翻译覆盖 150 种语言，支持术语/格式等指令跟随
- Omni 系列集成图像翻译、中英文 ASR 与双向中英语音翻译
- 提供 GGUF（llama.cpp）、FP8/NVFP4（vLLM）量化权重
- 提供 OpenAI 兼容的免费在线 API 与在线 Demo

## 适用场景

- 将文本、图片或文档翻译成多语言
- 为中文/英文语音生成字幕或跨语言配音
- 本地部署量化模型做翻译推理

## 场景标签

`语音识别` `多模态` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L4:  A Multilingual, Multimodal Translation Model Family Multimodal Translation (Vision & Audio), Controlled Dubbing, an
> L84: Index-Translate is a family of multilingual, multimodal translation models built on Qwen3.5. The text models cover 
> L104: - **2026-10-03:** released official quantized builds across the family on Hugging Face and ModelScope — **GGUF** f

## 星数曲线

```mermaid
xychart-beta
    title "bilibili/Index-Translate 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2197 --> 2386
    line [2212, 2227, 2247, 2260, 2272, 2275, 2277, 2291, 2316, 2327, 2336, 2343, 2349, 2313, 2315, 2322, 2326, 2300, 2305, 2312, 2318, 2329, 2335, 2349, 2356, 2359, 2371]
```

2026-12-01 2,212 → 2026-12-30 2,371（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `b6d80948c6af` · [字段定义](../../DATASET.md)*
