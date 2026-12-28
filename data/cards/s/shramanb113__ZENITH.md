# shramanb113/ZENITH

⭐ 35 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/shramanb113/ZENITH) · [官网](https://shramanb113.github.io/ZENITH/) · 个人维护

**给 AI agent 提供本地混合检索与引用来源的搜索库**

ZENITH 以库/CLI/MCP server 形式运行在应用进程内，无需数据库服务与 API key。索引本地文件（文本、Markdown、代码、HTML、PDF、OCR 图片）为段落，按关键词、拼写容错、近似音与语义混合检索，返回带文件与行号的编号引用并输出 0-1 校准的 relevance，可返回“不知道”。提供 Go/Node/Python SDK、LangChain/Vercel AI SDK/Mastra 适配器及 Chroma 兼容 HTTP 端点；内置 gte-small 嵌入模型，可选 Ollama 或 OpenAI 兼容 API。捆绑模型为英文，其他语言 relevance 不可信。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 关键词、拼写容错、近似音与语义的混合检索，返回带文件与行号的编号引用
- 无服务器、无容器：库进程内运行，索引为单个文件，含写前日志保证崩溃安全
- MCP server 一条命令注册到 Claude Code、Cursor、Codex
- 内置 gte-small 离线嵌入模型，可选 Ollama 或 OpenAI 兼容 API，relevance 按自身索引校准

## 适用场景

- 给编码 agent 接入本地代码与文档搜索并要求引用出处
- 在本地文档/PDF 上做带 relevance 判定的隐私问答检索
- 通过 Chroma 兼容端点为现有应用替换检索后端

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **Search for AI agents that runs inside your app.**
> L56: ## Use it with your agent framework
> L153: `go get github.com/shramanb113/ZENITH/pkg/zenith` (0.2.1 or later). For search by meaning, pass your API key (`zen

## 星数曲线

```mermaid
xychart-beta
    title "shramanb113/ZENITH 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-12-26 35 → 2026-12-28 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ece7f1b6cc6a` · [字段定义](../../DATASET.md)*
