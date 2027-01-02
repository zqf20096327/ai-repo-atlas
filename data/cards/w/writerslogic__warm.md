# writerslogic/warm

⭐ 30 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/writerslogic/warm) · [官网](https://writerslogic.com/warm) · 组织维护

**给 AI agent 与应用提供的本地优先记忆与向量检索引擎**

WARM 是 WritersLogic 开发的 Rust 记忆引擎，将文本、向量与事实存于本机目录，提供词干化 BM25 与精确余弦混合检索、图向量索引、记忆 API（remember/recall/forget/explain）及向量符号事实库。支持进程内嵌入、HTTP 服务与 MCP 接入，无网络调用与遥测。提供 Rust/Python/Node.js 包，附 LangChain、Mastra、OpenAI Agents、Vercel AI SDK 适配器。限制包括单写者锁与 0.6.1 历史 AGPL 许可。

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

- 本地优先：数据存于本机目录，无网络调用、无遥测
- 记忆 API（remember/recall/forget/explain）与向量符号事实库
- Rust/Python/Node.js 嵌入引擎 + HTTP SDK + MCP server 启动器
- 与 LangChain/Mastra/OpenAI Agents/Vercel AI SDK 的子路径适配器

## 适用场景

- 为 MCP 客户端提供持久本地记忆
- 在应用内嵌进程本地文档搜索与向量检索
- 替换 Chroma 或 LanceDB 作为 agent 记忆层
- 为 Anthropic 客户端侧记忆工具提供后端

## 场景标签

`Agent 记忆` `语义搜索` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L16: WARM (WritersLogic Adaptive Retention & Memory), from **WritersLogic**, is a Rust engine that stores text, vectors 
> L83: |npm|`warm-mcp`|MCP server launcher: persistent local memory for MCP clients|
> L88: |PyPI|`warm-integrations`|Agent and RAG framework adapters for Python|

## 星数曲线

```mermaid
xychart-beta
    title "writerslogic/warm 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-03 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a5dba292284e` · [字段定义](../../DATASET.md)*
