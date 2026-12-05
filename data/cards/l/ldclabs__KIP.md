# ldclabs/KIP

⭐ 92 · HTML · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ldclabs/KIP) · [官网](https://anda.ai) · 组织维护

**AI agent 持久记忆与学习的开放协议**

KIP 2.0 定义 agent 记忆的线协议与数据模型：区分命题、断言与信念（读时投影计算），支持三种不可变历史变更、证据溯源、版本化 schema 包，以及 Watch/action_gate/依赖遍历/负载清除四项主动机制；后果通道记录决策结果并支撑 Skill 的 proposed→trialed→adopted→revoked 生命周期。提供 TypeScript 工具链、MCP 服务器、VS Code 扩展与参考实现 Anda Brain，面向构建带持久记忆 agent 的开发者。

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

- 命题/断言/信念三层模型，信念在读时由 Epistemic Projection 计算
- 三种变更各自保留历史：世界变化、论断纠错、记录修复
- 后果通道：Outcome Evidence 由非行动方写入，支撑 Skill 试炼生命周期
- 提供 MCP 服务器、TypeScript 工具包与 VS Code 扩展等开发工具

## 适用场景

- 为 agent 提供可审计、可移植的持久记忆层
- 需要在证据与信念分离前提下管理知识的状态系统
- 通过真实结果反馈修订 agent 技能与偏好的学习流程

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # KIP 2.0 — Cognitive State Protocol for Agent Memory
> L21: - **Agent integration:** Memory Interface, the Agent memory card, the native KIP 2.0 MCP server (`@ldclabs/kip-mcp`
> L88: KIP does not define an admission threshold, an interruption policy, a salience algorithm, a consolidation schedule,

## 星数曲线

```mermaid
xychart-beta
    title "ldclabs/KIP 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-12-05"]
    y-axis "stars" 87 --> 93
    line [91, 88, 91, 92, 92]
```

2026-11-02 91 → 2026-12-05 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3a53c8310962` · [字段定义](../../DATASET.md)*
