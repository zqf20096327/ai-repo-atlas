# piazzatron/anki-smart-notes

⭐ 40 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/piazzatron/anki-smart-notes) · [官网](https://smart-notes.xyz) · 组织维护

**Anki 插件：用 AI 为卡片字段生成文本、语音与图片**

面向 Anki 记忆卡应用的插件，将笔记类型的任意字段转为 Smart Field：用户用自然语言描述需求，插件调用 AI 生成文本例句、TTS 语音或图片并填入字段，字段间可级联（例句可再转语音或配图）。支持逐条手动生成、后台自动增强或一键批量处理整副牌组。通过 Anki 的 add-on 代码安装，采用付费模式并附免费试用，要求 Anki 2.1.50 及以上 Qt6 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述即可为任意字段生成文本、TTS 语音或图片
- Smart Field 可级联：例句字段可被朗读或配图
- 支持单条手动、后台自动与万级卡片一键批量三种生成方式
- 文本模型覆盖 OpenAI、Anthropic、Google，TTS 提供 80+ 语言 1000+ 声音

## 适用场景

- 给语言学习卡片批量生成例句和发音音频
- 为医学生卡片自动补充插图与解释文字
- 对已有牌组做批量 AI 增强，逐字段填充内容

## 场景标签

`语音合成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Smart Notes is an add-on for Anki, the spaced-repetition flashcard app. It turns any field on your note types into a
> L11: **Install:** in Anki, go to **Tools → Add-ons → Get Add-ons...** and enter `1531888719`. Smart Notes is paid, with 
> L13: - **Text models:** Auto, or GPT-6.1 Sol, GPT-6.1 Terra and GPT-6 Luna (OpenAI); Claude Opus 5.5, Sonnet 5.5 and Hai

## 星数曲线

```mermaid
xychart-beta
    title "piazzatron/anki-smart-notes 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 39 --> 42
    line [40, 41, 40, 40]
```

2026-12-04 40 → 2027-01-02 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `870426631114` · [字段定义](../../DATASET.md)*
