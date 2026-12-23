# memrohq/memro

⭐ 34 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/memrohq/memro) · [官网](https://memro.co) · 组织维护

**给多个编码 agent 提供跨会话记忆与文件协调**

面向使用多个 AI 编码工具的开发者的长期记忆与协调层：一个工具中保存的决策、修复或偏好会在后续会话及其他工具中回取；规则写入 .memro/rules.md 并在每次提示时展示给所有 agent；跨 worktree 时基于 Git 合并预测与变更行范围做冲突提示，支持 agent 列表查看与消息传递。架构为 Go HTTP API + PostgreSQL/pgvector，混合向量与全文检索（RRF），提供 MCP server、CLI 与 Python/JS/Go SDK，可用 Memro Cloud 或 Docker 自托管。许可证为 PolyForm Noncommercial，商业使用需订阅或商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话、跨工具记忆：LongMemEval 496 题中 90% 将所需历史对话置于 top-10 检索结果
- 规则文件 .memro/rules.md 在每次提示时展示给所有接入的 agent
- 跨 worktree 冲突协调：memro plan 声明模块、memro land 排队分支、活动 worktree 保护
- MCP server（stdio 与 SSE HTTP）、CLI 与 Python/JavaScript/Go 官方 SDK

## 适用场景

- 让 Claude Code 与 Cursor 之间共享项目决策与规则记忆
- 多个 agent 同时开发时避免相互覆盖文件
- 接入 Slack/GitHub/Linear 等团队上下文作为记忆来源

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Your coding agents remember what earlier sessions learned, follow the rules you set in every tool, and stop overwr
> L118: Memro runs a Go HTTP API backed by PostgreSQL and pgvector. Search queries combine vector cosine similarity and fu
> L46: `github.com/memrohq/memro` is the single public repository for Memro: the Go server, official SDKs (Python, JavaScr

## 星数曲线

```mermaid
xychart-beta
    title "memrohq/memro 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23 --> 35
    line [24, 25, 26, 28, 29, 30, 33, 34, 34]
```

2026-11-24 24 → 2026-12-23 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `84026dfdfead` · [字段定义](../../DATASET.md)*
