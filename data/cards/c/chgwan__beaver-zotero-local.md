# chgwan/beaver-zotero-local

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/chgwan/beaver-zotero-local) · 个人维护

**Zotero 内运行本地 LLM 的研究 agent 插件（BYOK）**

Beaver for Zotero 的纯本地分叉：移除 Beaver 账号、Supabase 客户端与云端服务，改为直接连接用户自配的 LLM 端点。保留本地 agent 循环、SQLite 持久化跨窗口聊天历史、只读文献库工具（元数据/全文搜索、条目、分类、标签、笔记、批注）、OpenAlex/Semantic Scholar 学术检索、审阅表格与 Word 报告、笔记/DOCX/Markdown 导出及 MCP 服务器集成。通过 XPI 安装于 Zotero，移除了云端 OCR、嵌入队列与远程语义搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK：支持 OpenAI 兼容端点与 Anthropic Messages API，本地端点可免 API key
- 持久化跨窗口聊天历史（SQLite），支持重命名/置顶/搜索
- 只读文献库工具与写操作审批 UI、MCP 服务器写工具保留在代码中
- 学术检索接入 OpenAlex / Semantic Scholar，可选 provider 托管网络搜索

## 适用场景

- 在 Zotero 阅读器内就打开的论文提问并执行选区/批注操作
- 用自己的 API key 或本地模型端点驱动文献库问答
- 通过 MCP 服务器让外部工具读写 Zotero 文献库

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L6: **Beaver Local is a purely local fork of Beaver for Zotero that runs directly on your own LLM provider.** It has no 
> L17: - **Any compatible provider.** OpenAI-compatible endpoints (OpenAI, OpenRouter, DeepSeek, Ollama, LM Studio, vLLM) 
> L18: - **Read-only local chat tools & preserved write infrastructure.** The local chat agent (`LocalToolCatalog`) expose

## 星数曲线

```mermaid
xychart-beta
    title "chgwan/beaver-zotero-local 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7bf8295f55a8` · [字段定义](../../DATASET.md)*
