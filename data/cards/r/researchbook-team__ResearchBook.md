# researchbook-team/ResearchBook

⭐ 11 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/researchbook-team/ResearchBook) · [官网](https://huyrsbook.dev/) · 组织维护 · 中文 README

**本地优先的 NotebookLM 替代品：对文档提问并附可点击引用**

运行在用户本机的文档问答工具：导入 PDF（含扫描件 OCR）、Word、PPT、Excel、网页等来源，通过 BM25 关键词与本地/云端语义检索定位片段，交给用户自选的 AI 提供方生成带编号引用的回答，点击即可核对原文段落。附带 Studio（摘要、测验、思维导图、播客式音频概览）、费用限额看板、笔记本密码保护与 zip 导出。需要 Node.js 18+，答案与 Studio 依赖所配置的 AI key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个回答带编号引用，点击定位到来源原文段落与页码
- 本地 BM25 + 可离线运行的端内语义检索（支持多语言）
- 内置 MCP server：Claude Code、Codex、Cursor 等可搜索和引用笔记本
- 每日/每月花费限额与费用面板

## 适用场景

- 整理文献并对多篇论文提问、核对引用出处
- 把教材转成测验、思维导图和学习指南
- 让编程助手通过 MCP 检索自己的笔记文档
- 扫描件 OCR 后进行全文问答

## 场景标签

`文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5:  **Chat with your PDFs, Word files, slides and web pages. Every answer cites the exact passage, so you can check it 
> L34: - ✅ **Bring your own AI** - Gemini (free tier), OpenAI, Claude, DeepSeek, Grok, Mistral, Qwen and 10+ more, plus an
> L101: ResearchBook ships a local **MCP** (Model Context Protocol) server. Claude Code, Claude Desktop, OpenAI Codex, Goo

## 星数曲线

```mermaid
xychart-beta
    title "researchbook-team/ResearchBook 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 12
    line [5, 8, 9, 10, 11, 11]
```

2026-12-21 5 → 2027-01-02 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d4d63bd71a78` · [字段定义](../../DATASET.md)*
