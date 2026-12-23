# getyak/leafhour

⭐ 67 · JavaScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/getyak/leafhour) · [官网](https://leafhour.com) · 个人维护 · 中文 README

**面向个人读者的开源阅读 Agent：边读书边提问并核验出处**

开源阅读应用，提供 Web、macOS、iPhone/iPad 多端阅读器，支持导入 PDF/EPUB/TXT/Markdown 并保留阅读进度。阅读时可向内置 Agent 提问，答案附引文可跳回原文；支持原文与译文对照、语音朗读（在线 TTS 与 Mac 端侧 Qwen3-TTS 离线合成）、高亮笔记检索与 Markdown 导出。阅读与导入书籍无需 AI key；Agent 功能需配置 DeepSeek API key，Mac 端可切换为本地安装的 Codex CLI、Claude Code 等引擎。代码采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选中文本提问，答案带可跳转的原文引文
- MCP 与 A2A 接口向外部 Agent 开放书籍工具（读取章节、检索原文、获取引文）
- 原文/译文并排对照，直译与意译分存
- Mac 端 Apple silicon 可下载 Qwen3-TTS 0.6B/1.7B 离线朗读

## 适用场景

- 读经典或自有电子书时对某句话提问并核对出处
- 原文与译文对照阅读外语书籍
- 用高亮、笔记和阅读日历记录并导出读书过程
- 让外部 Agent 通过 MCP 检索书库并生成重读计划

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: **Leafhour is an open-source reading agent.** Ask about a sentence, check the passage the answer cites, and read on.
> L38: Use Node.js 22.13 or later in the 22.x series. Reading and importing books work without an AI key.
> L49: For the reading agent and AI translation, create `.env` from `.env.example` and set `DEEPSEEK_API_KEY`. See configu

## 星数曲线

```mermaid
xychart-beta
    title "getyak/leafhour 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-23"]
    y-axis "stars" 17 --> 73
    line [21, 64, 69, 64, 69, 67, 67]
```

2026-12-05 21 → 2026-12-23 67（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `923c4deefbfb` · [字段定义](../../DATASET.md)*
