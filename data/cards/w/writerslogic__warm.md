# writerslogic/warm

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/writerslogic/warm) · [官网](https://writerslogic.com/warm) · 组织维护

**为 AI Agent 提供本地优先的关联记忆与向量检索引擎**

Rust 引擎在本地目录中存储文本、向量与事实，提供词干 BM25 与精确余弦混合检索、图向量索引、记忆 API（remember/recall/forget/explain）及向量符号事实存储；不做网络调用、无遥测。以 Rust 库为内核，分发 npm/PyPI/crates.io 多个包，含嵌入式引擎绑定、HTTP 客户端/服务器与 MCP 服务器启动器；单写多读限制，文档搜索部分属常规混合检索。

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

- 混合检索 + 图向量索引 + 向量符号事实存储
- 记忆 API：remember/recall/forget/explain
- Rust/Python/Node.js 嵌入式绑定与 HTTP 服务两种形态
- MCP 服务器启动器，npx 一条命令接入编辑器/CLI

## 适用场景

- 为 MCP 客户端（Claude Code/Cursor 等）提供持久本地记忆
- 在应用内嵌进程式向量检索与记忆存储
- 从 Chroma/Qdrant/pgvector 等导入既有向量数据

## 场景标签

`向量数据库` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: A Rust engine that stores text, vectors and facts
> L25: vector-symbolic fact store. Use it inside your application, over HTTP, or from an MCP client. The
> L134: |Python frameworks|LangChain, LangGraph, LlamaIndex, Haystack, DSPy, OpenAI Agents, Pydantic AI, smolagents, LiteL

## 星数曲线

```mermaid
xychart-beta
    title "writerslogic/warm 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-18", "2026-12-24"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-25 28 → 2026-12-24 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5ad5f2f6c7ab` · [字段定义](../../DATASET.md)*
