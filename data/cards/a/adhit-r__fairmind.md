# adhit-r/fairmind

⭐ 20 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/adhit-r/fairmind) · [官网](https://www.fairmind.xyz) · 个人维护

**面向模型与 Agent 的开源 AI 治理与审计证据工作台**

以工作流形式治理 AI 系统与 Agent 的平台：每个工作流由 collect/check/suggest/decide 等步骤链组成，agent 可起草步骤，人工在每个 gate 审批；90 个工作流、109 项评估、51 个框架目录（ISO 42001、NIST AI RMF、EU AI Act 等）通过 29 个通用控制交叉映射，证据落在哈希链账本上可供事后核验。提供 CLI、GitHub Action、Python SDK 与 MCP server 接入发布门禁。声明不做认证、不在请求路径上、不自动批准发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 90 个 agentic 工作流 / 21 个包，覆盖 Govern/Evaluate/Secure/Comply 四支柱
- 51 个治理框架目录，539 条需求经 29 个通用控制与 922 条交叉映射关联
- 哈希链账本记录每步决策与证据，可导出只读审计链接与离线 verify
- 发布门禁五项检查输出 go/conditional_go/no_go，含 EU AI Act Art 5 筛查

## 适用场景

- 为 ISO 42001 / EU AI Act 等框架准备可审计的合规证据
- 对上线前的 AI 系统跑公平性、提示注入、PII 泄露等评估并做发布门禁
- 只读接入 Claude Managed Agents 配置，检查高风险工具与影子 MCP 服务器
- 在 CI 中用 GitHub Action 把发布门禁嵌入流水线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L22: FairMind governs AI systems, including LLM applications and AI agents, by running governance as **workflows**. Each
> L30: |**51** frameworks in the catalogue, **38** with decomposed requirements|**539** requirements, linked through **29*
> L44: |**Evaluations**|Run any of the 109 evaluations, given the input it needs: on uploaded files, against your live AI 

## 星数曲线

```mermaid
xychart-beta
    title "adhit-r/fairmind 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-20", "2026-12-22"]
    y-axis "stars" 15 --> 21
    line [17, 16, 17, 18, 19, 20, 20]
```

2026-11-23 17 → 2026-12-22 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fa2c53c6653d` · [字段定义](../../DATASET.md)*
