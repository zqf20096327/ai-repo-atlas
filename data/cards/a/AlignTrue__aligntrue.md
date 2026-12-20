# AlignTrue/aligntrue

⭐ 26 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/AlignTrue/aligntrue) · [官网](https://aligntrue.ai) · 组织维护

**面向团队的 AI 运行记录与审计平台**

AlignTrue 自述为 AI 的 system of record，围绕可信与可审计组织能力：记录模型看到什么、如何决策、执行了什么（receipts），强调确定性行为、envelopes-first 设计与可重建的投影（rebuildable projections），支持审计、回滚与确定性恢复，用于约束 agent 行为漂移。当前为 Beta 状态，API 与契约可能变动；采用本地优先架构，核心流程可在无云依赖下运行。另有独立的 Sync 工具仓库管理 AI 规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 receipts 与可审计性为核心的 AI 运行记录（system of record）
- 确定性恢复、回滚与重放（replay）能力
- 本地优先：核心流程无云依赖运行
- envelopes-first 设计与可重建投影

## 适用场景

- 让 AI agent 在生产环境中的决策与行为可追溯
- 治理多 agent 的行为漂移问题
- 为 AI 输出保留审计凭据以支撑回滚与恢复

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: AlignTrue is the system of record for AI. Models commoditize, trust doesn't. We lead with receipts and auditability,
> L13: - **If you can’t replay it, you can’t run it.** Real operations need auditability, rollback, and deterministic reco
> L18: - Local-first: core flows run without cloud dependencies.

## 星数曲线

```mermaid
xychart-beta
    title "AlignTrue/aligntrue 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-20"]
    y-axis "stars" 25 --> 28
    line [27, 26, 26]
```

2026-11-21 27 → 2026-12-20 26（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6bf3ca6f269d` · [字段定义](../../DATASET.md)*
