# ldclabs/KIP

⭐ 92 · HTML · MIT · 推送 2026-11-18 · [GitHub](https://github.com/ldclabs/KIP) · [官网](https://anda.ai) · 组织维护 · 中文 README

**AI Agent 的持久记忆与学习开放协议**

KIP（Knowledge Interaction Protocol）是面向 AI Agent 持久记忆与学习的开放协议：将经验、证据、知识与技能组织为可携带、可审计的认知状态。核心机制包括真值中立的 Proposition 与携带立场/证据的 Assertion 分离、读取时经 Epistemic Projection 计算 Belief、三类变更保留独立历史、Watch/action_gate 等主动层机制，以及通过 Outcome Evidence 与 Skill 生命周期连接结果反馈。协议只定义信号，策略由 Brain 实现层持有。当前默认版本 2.0 为规范草案，v1.0 已冻结供迁移参考；仓库不含生产引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Proposition 与 Assertion 分离，Belief 为读取时计算结果而非存储字段
- 三类变更（世界变化/声明有误/记录错误）保持各自历史可审计
- 认知状态可导出为签名 Cognitive Capsule，导入由目的地治理
- 协议定义信号，准入/巩固等策略归可替换的 Brain 实现

## 适用场景

- 为 AI Agent 提供持久、可审计的记忆服务
- 需要区分'说过的话'与'当前采信内容'的知识管理
- 在不同部署间迁移 Agent 认知状态
- 记录决策的真实结果以修正后续行为

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # KIP 2.0 — Cognitive State Protocol for Agent Memory
> L89: KIP does not define an admission threshold, an interruption policy, a salience algorithm, a consolidation schedule,
> L105: This repository defines the protocol and its tooling; it does not contain a production engine or Brain. Each imple

## 星数曲线

```mermaid
xychart-beta
    title "ldclabs/KIP 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-29"]
    y-axis "stars" 87 --> 93
    line [88, 91, 88, 91, 92, 92]
```

2026-10-27 88 → 2026-11-29 92（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7271097df188` · [字段定义](../../DATASET.md)*
