# jose-compu/logosdb

⭐ 14 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jose-compu/logosdb) · [官网](https://jose-compu.github.io/logosdb/) · 个人维护

**面向 agent 记忆与 RAG 的嵌入式向量数据库，零配置**

嵌入式向量数据库，C++ 核心以 mmap 文件存储向量并用 HNSW（hnswlib）检索，提供 Python 与 Node 绑定共享同一磁盘格式。功能含 cosine/内积/L2 距离、时间戳与 id 过滤、批量检索、混合词法融合、fp16/int8 存储、单句柄线程安全 API。另提供 logosdb-mcp-server 本地 MCP 服务为 Claude Code、Codex 等 MCP 客户端索引项目文件，附 n8n 节点与框架适配器。内含基准测试数据（100k 向量、recall@10 0.954）。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++ 核心 mmap 存储 + HNSW 检索，Python/Node 绑定共享同一磁盘格式
- MCP server 为 Claude Code、Codex 等 MCP 客户端索引文件与文本
- LangChain/LlamaIndex 适配器与 n8n 节点
- 可选 MiniLM 本地嵌入示例

## 适用场景

- 为 AI agent 添加本地持久化的记忆存储
- 搭建本地/私有化 RAG 系统的向量存储层
- 通过 MCP 为编码助手索引项目文件做语义检索

## 场景标签

`向量数据库` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: LogosDB is an embedded vector database for agent memory and RAG. The C++ core stores vectors in mmap-backed files an
> L24: ## Framework adapters (1.13.0)

## 星数曲线

```mermaid
xychart-beta
    title "jose-compu/logosdb 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d99077b99f07` · [字段定义](../../DATASET.md)*
