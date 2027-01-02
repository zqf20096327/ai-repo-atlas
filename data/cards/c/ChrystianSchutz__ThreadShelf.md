# ChrystianSchutz/ThreadShelf

⭐ 30 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ChrystianSchutz/ThreadShelf) · [官网](https://chrystianschutz.github.io/ThreadShelf/) · 个人维护

**本地归档与语义检索多平台 AI 对话历史，并支持续聊**

将 ChatGPT、Claude、Google AI Studio、OpenRouter、LM Studio、Grok 及 Codex/Claude Code 会话导出解析为统一格式，本地生成嵌入并存入 LanceDB，提供语义与精确搜索、完整线程重建、Markdown 导出、单文件备份恢复。生成层可选：默认经 loopback llama.cpp 运行本地 GGUF 模型续聊或问答（带编号来源），OpenRouter 为显式标记的外部选项。通过 npm 分发，提供 React UI、CLI、HTTP API 与 MCP stdio server 四种前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多平台对话导出归一化解析，ZIP 导入带预览
- 本地嵌入 + LanceDB 语义搜索与精确匹配双模式
- 同一索引提供 Web UI、CLI、HTTP API 与 MCP server
- 本地 llama.cpp 续聊与带来源引用的档案问答，OpenRouter 为外部可选项

## 适用场景

- 找回记不清措辞的历史 AI 对话
- 在本地续聊导出的旧线程
- 让 MCP 客户端检索过去的会话作为上下文
- 把 Obsidian/Logseq 笔记与对话档案联动检索

## 场景标签

`知识库管理` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **Local-first archive, semantic search, and continuation for your AI conversations.**
> L16: The archive pipeline—parsing, embeddings, LanceDB storage, search, HTTP API, and
> L93:  without configuring any LLM. When generation is wanted, the primary engine is
> L96: - **One index, three front-ends.** The same archive is searchable from the web UI,

## 星数曲线

```mermaid
xychart-beta
    title "ChrystianSchutz/ThreadShelf 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 31
    line [23, 24, 25, 26, 27, 28, 29, 30, 30]
```

2026-12-04 23 → 2027-01-02 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a7aed23dab2b` · [字段定义](../../DATASET.md)*
