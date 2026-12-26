# bilibili/Index-Translate

⭐ 2,349 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/bilibili/Index-Translate) · [官网](https://index-translate.bilibili.com) · 组织维护 · 中文 README

**bilibili 开源的多语言多模态翻译模型家族，覆盖文本/图像/语音翻译**

基于 Qwen3.5 构建的翻译模型家族，含 2B/9B/35B-A3B 三个规模与 Omni 多模态版本。文本模型覆盖 150 种语言并遵循术语、格式、内容保留等翻译指令；Omni 版本增加图像翻译、中英语音识别与双向语音翻译。配套 Index-Echo 语音转字幕/克隆配音、Index-Homura 音节控制配音、Index-NativeLong 长文档翻译。权重发布于 Hugging Face 与 ModelScope，提供 GGUF/FP8/FP4 量化版本，并开放免费 OpenAI 兼容 API 与在线 Demo。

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

- 文本翻译覆盖 150 种语言并支持翻译指令跟随
- Omni 版本支持图像翻译、中英 ASR 与双向语音翻译（内置视觉编码器，无外部 OCR 依赖）
- 提供 GGUF、FP8（W8A8）、NVFP4（W4A4）官方量化权重
- 免费公共 API，OpenAI 兼容格式，无需本地 GPU

## 适用场景

- 对长文档做术语一致的多语言翻译
- 语音转字幕或保留说话人音色的跨语言配音
- 按目标音节数控制译文以适配配音时间轴
- 通过免费 API 直接调用翻译服务而无需自建 GPU

## 场景标签

`语音识别` `多模态` `OCR` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L4:  A Multilingual, Multimodal Translation Model Family Multimodal Translation (Vision & Audio), Controlled Dubbing, an
> L81: Index-Translate is a family of multilingual, multimodal translation models built on Qwen3.5. The text models cover 
> L15: > **New: Index-Translate-Omni 2B / 9B / 35BA3B** brings together text translation, image translation, Chinese/Engli

## 星数曲线

```mermaid
xychart-beta
    title "bilibili/Index-Translate 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2166 --> 2365
    line [2182, 2194, 2203, 2212, 2227, 2247, 2260, 2272, 2275, 2277, 2291, 2316, 2327, 2336, 2343, 2349, 2313, 2315, 2322, 2326, 2300, 2305, 2312, 2318, 2329, 2335, 2349]
```

2026-11-27 2,182 → 2026-12-26 2,349（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a49ca66021f7` · [字段定义](../../DATASET.md)*
