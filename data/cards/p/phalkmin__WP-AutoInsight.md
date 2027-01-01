# phalkmin/WP-AutoInsight

⭐ 14 · PHP · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/phalkmin/WP-AutoInsight) · [官网](https://wpautoinsight.phalkmin.me/) · 个人维护

**WordPress 定时 AI 写作插件：多模型生成、成本预估、草稿审核**

面向 WordPress 站点的定时 AI 内容插件：按关键词或主题库定时生成文章、配图（GPT Image/Stability AI/Gemini）、填充 SEO 字段并默认存为草稿供审核。用户接入自己的 OpenAI、Claude、Gemini、Perplexity 或 OpenRouter（300+ 模型）API key，无平台订阅费，运行前显示单篇成本预估，并提供 fallback 备用提供商、生成日志与音频转文章功能。安装方式为 WordPress 插件目录或上传文件夹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 定时与手动生成文章，默认存草稿待审核，可选自动发布
- 接入自有 API key（OpenAI/Claude/Gemini/Perplexity/OpenRouter），无加价
- 每篇生成前显示成本预估与生成日志追踪
- 音频转录成文、信息图生成、AI 重写已有文章

## 适用场景

- 为博客定时批量生产关键词主题的文章草稿
- 把会议录音或语音笔记转成结构化文章
- 给已发布文章批量刷新 SEO 标题与描述

## 场景标签

`AI 写作` `图像生成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L17: WP-AutoInsight writes a post, illustrates it, fills in the SEO fields and saves it as a draft for you to review. Th
> L31:  - Supports OpenAI, Anthropic Claude, Google Gemini and Perplexity models, plus 300+ models through OpenRouter with
> L45:  - Content saves as a draft by default. Automatic publishing is a setting you choose, globally or per topic

## 星数曲线

```mermaid
xychart-beta
    title "phalkmin/WP-AutoInsight 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `577960a8ead0` · [字段定义](../../DATASET.md)*
