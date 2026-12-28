# writerslogic/warm

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/writerslogic/warm) · [官网](https://writerslogic.com/warm) · 组织维护

**为 AI agent 提供本地优先的记忆存储与向量检索引擎**

WARM 是 Rust 编写的本地记忆引擎，将文本、向量与事实存于本机目录，提供词干化 BM25 与精确余弦混合检索、图向量索引、memory API（remember/recall/forget/explain）及向量符号事实存储。通过库内嵌、HTTP 服务或 MCP 客户端使用，无网络调用与遥测。提供 Rust/Python/Node 原生引擎包、HTTP SDK、MCP 启动器与多框架适配器。限制包括单写者模型与词项字典非加密的明示。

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

- 混合 BM25+余弦检索、图向量索引与向量符号事实存储
- Rust/Python/Node.js 原生引擎、HTTP SDK 与 warm-mcp 启动器多形态分发
- LangChain.js/Mastra/OpenAI Agents/Vercel AI SDK 等框架适配器
- 无网络调用、无遥测，可选加密存储 feature

## 适用场景

- 为 MCP 客户端或编辑器提供持久本地记忆
- 在应用内嵌入本地文档检索与向量搜索
- 作为 RAG 与 agent 框架的记忆后端

## 场景标签

`语义搜索` `向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: WARM (WritersLogic Adaptive Retention & Memory), from **WritersLogic**, is a Rust engine that stores text, vectors 
> L83: |npm|`warm-mcp`|MCP server launcher: persistent local memory for MCP clients|
> L88: |PyPI|`warm-integrations`|Agent and RAG framework adapters for Python|

## 星数曲线

```mermaid
xychart-beta
    title "writerslogic/warm 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-18", "2026-12-28"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-29 29 → 2026-12-28 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6e7f68369dcf` · [字段定义](../../DATASET.md)*
