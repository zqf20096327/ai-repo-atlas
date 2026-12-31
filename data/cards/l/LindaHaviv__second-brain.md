# LindaHaviv/second-brain

⭐ 17 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/LindaHaviv/second-brain) · 个人维护

**把个人内容存入 Oracle 数据库、供 AI 语义检索的第二大脑教程工程**

一个按步骤搭建的个人知识库工程：用 yt-dlp 收集内容，经 JSON Relational Duality 模型存入 Oracle AI Database 26ai，在库内生成嵌入并做语义检索；wiki 编译器自动生成引用原内容的主题页；研究型 agent 按 recall→act→verify→record 循环将运行记录写入 agent-memory 表并夜间固化为语义记忆；MCP 服务器让 Claude、ChatGPT 等客户端读写同一知识库。本地容器免费运行，上云为可选步骤，隐私靠 visibility 过滤与 OAuth 加邮箱白名单保障。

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

- 数据库内生成嵌入，语义检索不需 LLM key
- 四种 agent memory 与夜间固化机制，改进可用 SQL 检查
- MCP 服务器接入 Claude/ChatGPT，LLM_PROVIDER 可切换 anthropic/openai/ollama
- visibility 约束过滤私有数据，read 路径强制生效

## 适用场景

- 把视频、笔记、聊天记录统一到一个可语义搜索的知识库
- 让 AI 助手基于我自己的内容回答问题并引用出处
- 在 claude.ai/ChatGPT 里通过 MCP 访问我的私人资料
- macOS 本地免费跑通 RAG + agent memory 全流程

## 场景标签

`Agent 记忆` `知识库管理` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L41: - **Converse** — a Claude agent that researches over your content and writes each run to an
> L47: Full architecture: your sources flow through loaders (normalize, redact, classify, embed in-DB) into one Oracle AI 
> L172: **consolidation** distills those runs into durable `semantic_memory` facts. The **MCP server**

## 星数曲线

```mermaid
xychart-beta
    title "LindaHaviv/second-brain 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-17", "2026-12-28", "2026-12-31"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-01 15 → 2026-12-31 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `08a5a8419455` · [字段定义](../../DATASET.md)*
