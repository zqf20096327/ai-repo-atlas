# yantrikos/yantrikdb-server

⭐ 183 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/yantrikos/yantrikdb-server) · [官网](https://yantrikdb.com) · 个人维护

**面向 AI agent 的认知记忆数据库：去重、矛盾检测与时间衰减**

用 Rust 编写的记忆数据库，提供三种使用形态：嵌入式库（Python/Rust）、MCP 服务器（15 个记忆工具）与 HTTP 集群（HA、Prometheus、静态加密）。核心机制包括可配置半衰期的时间衰减、相似记忆合并、基于关系抽取的矛盾检测、实体图、从记忆模式派生的个性化特征与多信号评分。README 记录了基准修正声明与读性能问题仍然开放的说明。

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

- 时间衰减（可配置半衰期）与记忆合并（think() 整合重复片段）
- 基于关系抽取的矛盾检测（含已声明的两类限制）
- 15 个 MCP 工具：remember/recall/think/conflict/procedure 等
- 2-voter + 1-witness openraft HA 集群与内置 Studio 管理台

## 适用场景

- 给 Claude Code/Cursor 等 MCP 客户端加持久记忆层
- 多机/多租户共享 agent 记忆的集群部署
- 替代把记忆全量塞入上下文文件的方案

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: YantrikDB is different. It's a **cognitive memory engine** — embed it, run it as a server, or connect via MCP. It t
> L107: ## Get started in 60 seconds — Claude Code / Cursor / Windsurf
> L146: ### The 15 MCP tools your agent gets

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-server 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-07"]
    y-axis "stars" 175 --> 184
    line [176, 178, 179, 180, 181, 182, 183, 183]
```

2026-11-07 176 → 2026-12-07 183（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7171fcb3d7e3` · [字段定义](../../DATASET.md)*
