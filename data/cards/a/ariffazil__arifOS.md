# ariffazil/arifOS

⭐ 54 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/ariffazil/arifOS) · [官网](https://arif-fazil.com) · 个人维护

**AI agent 的治理内核：执行前按宪法规则裁决动作**

arifOS 是面向 AI agent 的独立策略内核，以 MCP 服务器形态运行：在已连接的执行器采取行动前，将提案对照 13 条宪法性地板（F1–F13）评估，返回 SEAL/SABAR/HOLD/VOID 四种裁决之一，人保留最终否决权（F13）。所有受治理动作在追加式账本 VAULT999 留痕。区分智能与权威、提案与执行，本体不生成内容、不执行工程变更，由人主导、A-FORGE 等联邦组件执行。README 明确列出尚未验证的部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器运行，任何支持 MCP 的 agent 均可接入（公开端点提供 9 个工具）
- 13 条非补偿性宪法地板与 SEAL/SABAR/HOLD/VOID 四级裁决
- F13 人类最终否决权，agent 不得自行授权后果性行动
- VAULT999 追加式账本与可见的诚实状态徽章（含未通过项）

## 适用场景

- 在 agent 执行部署/操作前做权限裁决与留痕
- 为多 agent 协作系统建立人类保留否决的治理边界
- 审计已授权动作的证据链与账本记录

## 场景标签

 · 领域:AI 安全与治理基础设施

## 证据(README 行号)

> L98: arifOS is a constitution with a codebase attached. It is the judging kernel of the arifOS Federation: before a cons
> L110: arifOS runs as a Model Context Protocol (MCP) server, so any agent that speaks MCP can call it, whatever model or 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6333dce43329` · [字段定义](../../DATASET.md)*
