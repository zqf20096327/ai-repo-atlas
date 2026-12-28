# superaligned-to/superaligned

⭐ 16 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/superaligned-to/superaligned) · [官网](https://superaligned.to) · 组织维护

**为人类与 AI agent 提供确定性记忆的 Rust 知识图谱引擎**

基于 PostgreSQL 的双时态知识图谱记忆引擎，Rust 编写，提供命名图、版本化 YAML 本体、原子写入批次与按 revision/as_of 的时间回溯读取。检索路径零模型调用，包含 BM25 词法搜索、结构化属性查询与 token 预算召回。通过 ACLP 协议钩子接入 27 个 agent harness 与 26 个 MCP 客户端，后台 worker 调用配置的 LLM 做记忆抽取，并提供 TypeScript/Python/Rust SDK 与 HTTP/MCP 接口。本地以 PostgreSQL 18 运行，无需 Docker，也支持 Docker Compose 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态图谱引擎：原子写入、硬删除与按 revision/as_of 的时间回溯读取
- 检索路径零模型调用：BM25、结构化查询、best-first 遍历与 token 预算召回
- ACLP 生命周期钩子接入 27 个 harness，支持 26 个 Streamable HTTP MCP 客户端
- 提供 TypeScript、Python、Rust 官方 SDK，动词式 API（remember/recall/search 等）

## 适用场景

- 给 Claude Code/Cursor 等 agent 接入本地持久化记忆图谱
- 自托管部署 agent 记忆服务（Docker Compose 到 VPS）
- 需要可审计、可回溯的记忆存储（时间旅行读取与硬删除）
- 用 SDK 为自定义 agent 集成 remember/recall 等记忆操作

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A deterministic, bitemporal knowledge graph engine on PostgreSQL.
> L17:  Works with Claude Code, Codex, OpenCode, OpenClaw, Hermes, Cursor, Gemini CLI, Copilot CLI, Kiro CLI, Amp, Cline C
> L62: - **Automatic capture & injection via ACLP:** ACLP (Agent Context Lifecycle Protocol) is the open lifecycle hook pr

## 星数曲线

```mermaid
xychart-beta
    title "superaligned-to/superaligned 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 17
    line [3, 4, 6, 10, 13, 16]
```

2026-12-13 3 → 2026-12-28 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ec7623e7f4b4` · [字段定义](../../DATASET.md)*
