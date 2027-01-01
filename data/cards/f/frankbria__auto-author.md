# frankbria/auto-author

⭐ 15 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/frankbria/auto-author) · 个人维护

**面向非虚构作者的分章节访谈式 AI 写书平台**

Auto Author 针对熟悉主题但难以下笔的非虚构长篇作者：先根据书籍概述生成可编辑目录，再逐章提出访谈问题，用户以文字或浏览器语音输入作答后，AI 按所选风格起草章节，并提供 TipTap 富文本编辑、段落风格转换与文本增强、每 3 秒自动保存及本地备份。导出支持 PDF/DOCX/EPUB/Markdown。免费试用限一章草稿与 30 次 AI 生成；Pro 为 Stripe 月订阅。AI 调用默认走 OpenAI，可通过 AI_BASE_URL 配置任意 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐章访谈问答生成草稿，支持 5 种写作风格
- 浏览器 Web Speech API 语音输入，音频不经服务器
- OpenAI SDK 兼容任意 OpenAI-compatible 端点（如 Ollama）
- 导出 PDF/DOCX/EPUB/Markdown，Pro 级 Stripe 订阅

## 适用场景

- 从零逐章口述/作答，让 AI 起草非虚构书稿
- 用 AI 生成并手动编辑全书目录结构
- 把成稿导出为 PDF/DOCX/EPUB 交付

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: it asks you questions for every chapter, by text or by voice, and drafts each
> L96: |AI|OpenAI SDK; any OpenAI-compatible endpoint (for example Ollama) via `AI_BASE_URL`|

## 星数曲线

```mermaid
xychart-beta
    title "frankbria/auto-author 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-27", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9d1a2a642968` · [字段定义](../../DATASET.md)*
