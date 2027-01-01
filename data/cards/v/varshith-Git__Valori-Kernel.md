# varshith-Git/Valori-Kernel

⭐ 20 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/varshith-Git/Valori-Kernel) · [官网](https://valori.systems/) · 个人维护

**面向 AI agent 记忆与 GraphRAG 的 Rust 向量图数据库**

以 Rust 编写的内核将向量与其图关系存储在同一数据库中，提供相似度检索、图跳查询（GraphRAG 端点）、agent 记忆整合端点与文档目录树查询。核心机制为确定性回放：Q16.16 定点算术与事件日志使同一事件序列重放出相同状态，BLAKE3 哈希与 valori-verify 支持离线核验，节点支持 as_of 时间点查询。提供 Docker 节点、Python/TypeScript SDK、进程内嵌入库与 MCP 服务，另有三节点 Raft 集群与 Prometheus/Grafana 监控部署指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量与图关系同库存储，提供 /v1/graphrag 一跳图检索端点
- Q16.16 定点算术与事件日志实现确定性回放，可离线核验状态哈希
- 提供 Python/TypeScript SDK、进程内库与 MCP agent 记忆服务
- 支持 as_of 历史时点查询与三节点 Raft 集群部署

## 适用场景

- 为 AI agent 存储和整合长期记忆
- 构建需要引用来源链接的 GraphRAG 检索
- 需要可复现、可验证检索结果的场景
- 回查数据库在历史时间点的检索结果

## 场景标签

`Agent 记忆` `向量数据库` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source vector and graph database for reproducible retrieval.**
> L15: Valori stores vectors and their relationships in a single Rust database. Find a passage by similarity, follow a lin
> L102: |Agent memory over MCP|`cargo build --release -p valori-mcp`|Client configuration|

## 星数曲线

```mermaid
xychart-beta
    title "varshith-Git/Valori-Kernel 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-31 20 → 2027-01-01 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ecfe480dfdbd` · [字段定义](../../DATASET.md)*
