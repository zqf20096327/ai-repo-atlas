# writerslogic/warm

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/writerslogic/warm) · [官网](https://writerslogic.com/warm) · 组织维护

**给 AI 代理提供本地持久记忆与向量检索的 Rust 引擎**

WARM 是以 Rust 编写的本地优先记忆引擎，把文本、向量与事实存于本机目录，提供 BM25 与精确余弦混合检索、图向量索引、向量符号事实存储，以及 remember/recall/forget/explain 记忆 API。可通过进程内库、HTTP 服务或 MCP 客户端使用，提供 npm、PyPI、crates.io 多语言包与 LangChain、Mastra 等框架适配器。无网络调用与遥测；单存储限制一个写入进程，容量数字为测试范围扫描而非保证。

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

- 本地存储的混合检索：词干 BM25 + 精确余弦
- 记忆 API：remember、recall、forget、explain
- 多语言绑定：Rust、Python、Node.js 及 C/Go/Java 等 source builds
- MCP 服务器包为 Claude Code、Cursor 等客户端提供本地持久记忆

## 适用场景

- 为 MCP 客户端配置本地持久记忆，无需运行服务器
- 在应用内嵌入向量检索与联想记忆能力
- 通过 importer 从 Chroma、Qdrant、FAISS 等迁移向量数据

## 场景标签

`语义搜索` `向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: A Rust engine that stores text, vectors and facts
> L25: vector-symbolic fact store. Use it inside your application, over HTTP, or from an MCP client. The
> L44: |npm|`warm-mcp`|MCP server launcher: persistent local memory for MCP clients|

## 星数曲线

```mermaid
xychart-beta
    title "writerslogic/warm 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-18", "2026-12-22"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-23 28 → 2026-12-22 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a680fa6a4b5b` · [字段定义](../../DATASET.md)*
