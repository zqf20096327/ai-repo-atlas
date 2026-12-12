# humanerd-drew/p-layer

⭐ 13 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/humanerd-drew/p-layer) · [官网](https://github.com/humanerd-drew/p-layer) · 个人维护 · 中文 README

**给 AI agent 的分层治理记忆库：规则写入代码而非提示词**

面向 AI agent 的持久化记忆库，将每条记忆归入 P0-P6 治理层并在写入时做调用者身份校验（未授权写入抛 WriteDenied 并记入审计日志）。检索融合 SQLite FTS5 与版本化嵌入（RRF 融合 + 加性重排），PostgreSQL 后端保持行为一致。提供 stdio MCP server（14 个工具）、只读 2D/3D 记忆图 UI、人工审批门与内置评测 harness（LongMemEval/LoCoMo 基准）。零依赖安装，本地单文件即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- P0-P6 分层 ACL：每次写入/更新/回滚校验调用者身份，拒绝写入记入 audit_log
- supersede 而非删除：forget/update 标记替代链，保留完整可查询谱系
- FTS5 + 版本化嵌入 RRF 混合检索，支持韩文/CJK 子串回退
- stdio JSON-RPC MCP server（14 工具）与只读 2D/3D 记忆图 UI

## 适用场景

- 为长期运行的 agent 提供带权限分级和审计的持久记忆
- 防止 agent 自行篡改安全规则类记忆（prompt-only 规则的替代）
- 通过 MCP 在 Claude Code/Cursor 等客户端注入规则与相关记忆
- 事故根因分析：基于 ontology 图的 trace/rca 链路查询

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: `p-layer` (`pip install p-layers`) is a **zero-dependency** local-first memory store, MCP server, and read-only 2D/
> L50: `p-layer serve` runs a zero-dependency newline-delimited JSON-RPC 2.0 MCP server over `stdio`. Call `context` at th

## 星数曲线

```mermaid
xychart-beta
    title "humanerd-drew/p-layer 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-09 13 → 2026-12-12 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `909e39fda4be` · [字段定义](../../DATASET.md)*
