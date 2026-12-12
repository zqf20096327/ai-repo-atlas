# piazzatron/anki-smart-notes

⭐ 40 · Python · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/piazzatron/anki-smart-notes) · [官网](https://smart-notes.xyz) · 个人维护

**Anki 插件：用 AI 为卡片字段生成文本/语音/图片**

面向 Anki 用户的 add-on，将笔记类型中的任意字段转为 Smart Field：用自然语言描述需求（如例句），由 AI 填充文本、TTS 音频或图片；字段间可级联，前一字段的句子可在后一字段被朗读或配图。支持后台自动增强、手动单条生成或一键批量处理整个牌组。通过 Anki 插件码安装，为付费软件并提供免费试用，需 Anki 2.1.50 及以上 Qt6 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意字段转为 Smart Field，自然语言描述即可生成文本/TTS/图片
- 字段级联：例句字段可被朗读或配图
- 三种工作流：后台自动、手动单条、一键批量处理万级笔记
- 文本模型覆盖 OpenAI、Anthropic、Google，TTS 提供 80+ 语言 1000+ 声音

## 适用场景

- 为语言学习卡片批量生成例句和发音音频
- 给医学等学科卡片自动补充图片和说明文字
- 为现有牌组一次性批量填充缺失字段

## 场景标签

`语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Smart Notes is an add-on for Anki, the spaced-repetition flashcard app. It turns any field on your note types into a
> L11: **Install:** in Anki, go to **Tools → Add-ons → Get Add-ons...** and enter `1531888719`. Smart Notes is paid, with 
> L13: - **Text models:** Auto, or GPT-6.1 Sol, GPT-6.1 Terra and GPT-6 Luna (OpenAI); Claude Opus 5.5, Sonnet 5.5 and Hai

## 星数曲线

```mermaid
xychart-beta
    title "piazzatron/anki-smart-notes 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-13 40 → 2026-12-12 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3b8f50063e56` · [字段定义](../../DATASET.md)*
