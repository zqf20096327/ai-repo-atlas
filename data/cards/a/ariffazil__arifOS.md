# ariffazil/arifOS

⭐ 54 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ariffazil/arifOS) · [官网](https://arif-fazil.com) · 个人维护

**AI agent 行为的宪法式治理内核：执行前先裁决**

arifOS 是一个面向 AI agent 的治理内核，以 MCP 服务器形式运行：agent 提出行动提案，内核按 13 条宪法条款（F1–F13）评估并返回 SEAL/SABAR/HOLD/VOID 四种裁决，任何受治理行动只有获得 SEAL 才可执行，且最终否决权（F13）保留给人类。所有裁决记录写入只追加账本 VAULT999。系统显式区分智能、裁决与执行三重职责，并自带联邦架构（AAA、A-FORGE、GEOX 等组件）。README 明确自述部分环节尚未被独立验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 条宪法条款的非补偿性裁决机制（SEAL/SABAR/HOLD/VOID）
- 以 MCP 服务器运行，任何支持 MCP 的 agent/框架均可接入，提供公共端点
- VAULT999 只追加账本记录每次受治理行动
- 人类最终否决权（F13），agent 不得自我授权

## 适用场景

- 为多 agent 系统加一道执行前的授权裁决层
- 需要可审计决策记录（账本回执）的 agent 部署
- 要求人类保留最终否决权的高后果自动化场景

## 场景标签

 · 领域:AI 治理/agent 基础设施

## 证据(README 行号)

> L26: |**What arifOS does**|Checks a proposed action against thirteen rules and answers `SEAL`, `SABAR`, `HOLD` or `VOID`
> L55: arifOS runs as a Model Context Protocol (MCP) server, so any agent that speaks MCP can call it, whatever model or f

## 星数曲线

```mermaid
xychart-beta
    title "ariffazil/arifOS 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2027-01-02"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-12-04 53 → 2027-01-02 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `62aff6a4c6d7` · [字段定义](../../DATASET.md)*
