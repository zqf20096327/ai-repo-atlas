# udjin-labs/mnemostack

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/udjin-labs/mnemostack) · 个人维护

**面向 agent 与应用的自托管混合记忆检索后端**

mnemostack 为跨会话保存上下文并提供检索证据：摄取笔记、消息、文档或应用事件后，用可配置的向量、词法、时间与可选图检索源生成融合排序结果，附带来源引用、失效与 as_of 有效性控制、逐阶段 trace 与降级标记。同一套记忆组件经 Python SDK、CLI、HTTP API 与 MCP server 四种接口暴露；服务端提供租户隔离、服务密钥鉴权、配额与计量等运维控制。部署依赖 Qdrant 1.20+，Memgraph 可选，README 未附安装命令于可见范围之外的部分不可断言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量 + BM25 + 时间 + 可选图的混合检索与 RRF 融合排序
- Python SDK / CLI / HTTP API / MCP 四种接口共享同一记忆后端
- 事实生命周期控制：失效标记、as_of 读取、来源引用解析
- 服务运维能力：租户隔离、服务密钥、配额、计量与导出

## 适用场景

- 让 agent 在重启后仍能检索此前摄取的上下文
- 为多应用/多 agent 提供租户隔离的记忆服务
- 对文档做基于检索证据的回答（RAG）
- 个人档案库被多个客户端共享查询

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L12: The Python SDK, CLI, HTTP API, and MCP server are interfaces to the same memory and retrieval components. Agent int
> L65: |MCP|An agent client needs memory tools in its existing tool protocol|MCP guide, host integrations|
> L75: Your application or agent keeps its current working context. mnemostack keeps the corpus you explicitly ingest and 

## 星数曲线

```mermaid
xychart-beta
    title "udjin-labs/mnemostack 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-03 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ad40bb10c95a` · [字段定义](../../DATASET.md)*
