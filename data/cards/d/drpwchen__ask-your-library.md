# drpwchen/ask-your-library

⭐ 10 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/drpwchen/ask-your-library) · [官网](https://drpwchen.com/posts/obsidian-vault-search/) · 个人维护 · 中文 README

**本地优先的个人笔记库语义搜索，回答附页码引用**

围绕同一本地 LanceDB 索引提供两个前端：Obsidian 插件（搜索/相关笔记/聊天）与 MCP 服务器（供 Claude Code 或任意 MCP 客户端调用 vault_search、textbook_search 等工具）。检索核心包括按标题分块索引、重排序（路径权重/时间加权）、以及基于 wiki-link 图的 Personalized PageRank 多跳扩展。嵌入与 Vault 模式聊天经 Ollama 本地运行，Hybrid/Free 聊天可选调用 claude CLI。需 Python 3.10+，从源码安装。作者为医生，称领域无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套索引同时支撑 Obsidian 插件与 MCP 服务器两种使用方式
- 嵌入与 Vault 模式聊天全部本地运行（bge-m3 + 本地 LLM）
- Personalized PageRank 图扩展驱动相关笔记与查询扩写（作者报告 sparse-bridge recall@10 从约 60% 升至约 84%）
- textbook/lecture 搜索返回以匹配位置为起点的摘录，可按参数取全文

## 适用场景

- 在数千条临床笔记中用自然语言按含义查找内容
- 让 Claude Code 直接把个人笔记库当工具搜索
- 阅读时在侧栏发现相关联的旧笔记
- 零 API 费用地对私人笔记做 RAG 问答

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **Ask your own library — textbooks, guidelines, lecture notes and your notes — and get answers that cite the page.**
> L11: Three tools that turn your Obsidian vault into a **semantically searchable, AI-chattable knowledge base** — running
> L30: |🔍 **Vault Search**|Type a question in natural language (any language) and get the most *semantically* relevant not
> L32: |💬 **Vault Chat**|Chat with your notes (RAG). Three modes: **Vault** (notes only, 100% local & free), **Hybrid** (n

## 星数曲线

```mermaid
xychart-beta
    title "drpwchen/ask-your-library 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-18"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-18 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1aeb746aec34` · [字段定义](../../DATASET.md)*
