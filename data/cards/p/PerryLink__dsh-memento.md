# PerryLink/dsh-memento

⭐ 149 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-memento) · [官网](https://www.npmjs.com/package/dsh-memento) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供带审批与审计的跨会话记忆插件**

dsh-memento 是 DeepSeek Harness 的社区记忆插件，提供 `ctx.memory` 能力接缝：区分 user/agent 双轨与 user-global/workspace 双层并设硬字符预算，写入经 `writePolicy`（ask/auto/off）审批门并落审计日志，默认存本地 SQLite（WAL、0600 权限），可选 JSON 后端与向量检索（需另配嵌入提供方）。新会话注入冻结快照，`memory_recall` 只读召回，另提供默认只读的 stdio MCP 服务器 `dsh-memento-mcp`。要求 DSH >=0.4.0-rc.1 且 Node ^24.22.3 || >=26.13.1，与 DeepSeek 官方无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两轨×两层硬字符预算，超限返回 BUDGET_EXCEEDED，防提示词膨胀
- writePolicy 审批门与审计日志，批量导入经有界单次审批
- 本地 SQLite 默认 0600 权限、零默认外网请求
- stdio MCP 只读桥接与 mem0/hermes/claude-code 记忆格式适配器

## 适用场景

- 长周期开发任务中让 agent 记住项目约定与个人偏好
- 需要逐次审批或批量审批才能写入记忆的团队流程
- 多客户端通过 MCP 只读访问同一份本地记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: 长周期开发任务中，模型每次新开会话都会忘记项目约定与个人偏好；但如果任由模型无节制自动写入记忆，又会迅速导致系统提示词膨胀、脏数据污染与不可追溯的隐蔽篡改。`dsh-memento` 为 DeepSeek Harness 提供有界
> L17: - **两轨 × 两层 × 硬字符预算**：区分 `user` / `agent` 双轨与 `user-global` / `workspace` 双层，并按 `agentPreset` 隔离；每轨每层均设硬字符上限（超限返回 `
> L19: - **可移植协议与多入口协同**：支持 `snapshotRefresh`（`frozen` / `live` / `delta`）、`recall.taskAware` 任务感知召回、`sharedUserGlobals`、W

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-memento 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 146 --> 150
    line [147, 148, 149, 149]
```

2026-12-03 147 → 2027-01-01 149（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8607b9f47072` · [字段定义](../../DATASET.md)*
