# writerslogic/warm

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/writerslogic/warm) · [官网](https://writerslogic.com/warm) · 组织维护

**面向 AI agent 的本地优先联想记忆与向量检索引擎**

WARM 是 Rust 编写的本地记忆引擎，将文本、向量与事实存储在机器上的目录中，提供 BM25 与精确余弦混合文档检索、图向量索引、memory API（remember/recall/forget/explain）及向量符号事实存储。不发起网络调用、不发送遥测。通过 cargo/npm/PyPI 提供多语言绑定，可嵌入应用、经 HTTP 访问或作为 MCP 服务器供 Claude Code、Cursor 等客户端使用。限制包括单写者存储与 sketches 非加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：无网络调用、无遥测，数据存于本机目录
- Rust/Python/Node.js 多语言引擎与 HTTP SDK
- MCP 服务器，适配 Claude Code、Cursor 等客户端
- LangChain/Mastra/OpenAI Agents/Vercel AI SDK 适配器

## 适用场景

- 为 MCP 客户端提供持久本地记忆
- 在应用内嵌入本地文档检索与向量搜索
- 通过适配器接入 agent/RAG 框架

## 场景标签

`向量数据库` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: WARM (WritersLogic Adaptive Retention & Memory), from **WritersLogic**, is a Rust engine that stores text, vectors 
> L83: |npm|`warm-mcp`|MCP server launcher: persistent local memory for MCP clients|

## 星数曲线

```mermaid
xychart-beta
    title "writerslogic/warm 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-18", "2026-12-26"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-27 28 → 2026-12-26 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1913d39315de` · [字段定义](../../DATASET.md)*
