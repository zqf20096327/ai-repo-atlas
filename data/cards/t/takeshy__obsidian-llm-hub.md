# takeshy/obsidian-llm-hub

⭐ 48 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/takeshy/obsidian-llm-hub) · 个人维护

**Obsidian 插件：笔记对话、语义检索与工作流自动化**

面向 Obsidian 用户的 AI 助手插件，提供三类功能：与所选 LLM 供应商的聊天界面、基于本地向量索引的库内语义搜索（RAG），以及带 27 种节点类型的可视化工作流构建器。通过函数调用让模型读取、写入和检索笔记，支持多供应商同时配置与聊天中切换模型，可配合 Ollama、LM Studio、vLLM 等本地运行时或 Antigravity/Claude Code/Codex 等 CLI 后端（账号认证、无需 API key）。提供编辑历史 diff 追踪、聊天历史加密、Gemini/OpenAI 实时语音对话；iOS 与 Android 为实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多供应商聊天：Gemini/OpenAI/Anthropic/OpenRouter/Grok/本地 LLM/CLI 后端
- 本地向量语义搜索（RAG），含专用搜索标签页与结果转聊天流程
- 可视化节点编辑器的工作流自动化（27 种节点类型）
- AI 笔记编辑历史 diff 追踪与聊天历史密码加密

## 适用场景

- 在 Obsidian 中用自然语言提问并让 AI 读取、编辑我的笔记
- 对整个 vault 做语义搜索找到相关笔记和 PDF
- 把多步骤的笔记处理任务做成可视化工作流自动执行
- 离线环境下用 Ollama 等本地模型聊天和检索

## 场景标签

`AI 助手` `知识库管理` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Free and open-source** AI assistant for Obsidian with **Chat**, **Workflow Automation**, and **Semantic Search (RA
> L13: - **Vault Operations** - AI reads, writes, searches, and edits your notes with function calling (Gemini, OpenAI, An
> L16: - **Semantic Search (RAG)** - Local vector search with dedicated search tab, PDF preview, and result-to-chat flow

## 星数曲线

```mermaid
xychart-beta
    title "takeshy/obsidian-llm-hub 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-17", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 43 --> 50
    line [44, 45, 46, 47, 48, 49, 48, 48]
```

2026-12-01 44 → 2026-12-31 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `3398c91fe149` · [字段定义](../../DATASET.md)*
