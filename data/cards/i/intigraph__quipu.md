# intigraph/quipu

⭐ 22 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/intigraph/quipu) · [官网](https://intigraph.github.io/quipu/) · 组织维护

**为 AI agent 提供受治理、带历史版本的知识图存储**

面向 AI agent 及其运营者的双时态知识存储：以 RDF 图形式追加记录事实、决策与工作历史，写入时可用 SHACL 形状校验，支持 SPARQL 1.1 查询、OWL 推理、来源溯源（episode 摄入与实体解析）、信任标签命名图、导入隔离验证与 SSE/WebSocket 变更流。可通过 CLI、REST、MCP、Python、Rust 库与 WebAssembly 使用，可离线运行。语义搜索需配置嵌入模型，关键词搜索无需模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态事实历史：按事务时间点查询图的历史状态
- SHACL 写入校验与 OWL 推理层（可回答 unknown）
- 来源溯源与实体解析的 episode 摄入
- 经隔离验证的分享/合并机制与有序变更流

## 适用场景

- 让多个 agent 共享带出处的项目事实与决策记录
- 按 SHACL 规则治理 agent 写入的知识
- 查询知识在任一历史时间点的状态
- 通过 MCP 将知识图接入 Claude Code 等 agent 客户端

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Quipu is a governed, bitemporal knowledge store for AI agents and the
> L19: earlier point. Use it from the command line, REST, MCP, Python or a Rust application.
> L38: |**Runs where you are**|One store behind a CLI, an HTTP server with a graph explorer, an MCP server, a Rust library

## 星数曲线

```mermaid
xychart-beta
    title "intigraph/quipu 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-22"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-23 19 → 2026-12-22 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f9af256ddfee` · [字段定义](../../DATASET.md)*
