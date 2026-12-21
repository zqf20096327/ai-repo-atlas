# NicoGenti/opencode-orchestrator-kit

⭐ 13 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/NicoGenti/opencode-orchestrator-kit) · [官网](https://nicogenti.github.io/opencode-orchestrator-kit/) · 个人维护

**给 OpenCode CLI 用户的多智能体编排插件：按成本路由任务并保存计划**

面向 OpenCode 2 的 npm 插件，将编码工作拆分为只路由不写代码的 orchestrator 与多个专项 agent（explorer/planner/developer-fixer/test-engineer/security 等），按五层模型分层把任务分配到更低价的模型，计划以 plan/ 看板文件形式存于仓库使工作可恢复。会话记忆为要点式并在约 3k token 后归档，profiler 首次运行检测技术栈并生成 300 行预算内的 repo map。需要用户自行配置至少一个 provider/model 映射，默认 profile 中的 provider ID 为占位。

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

- 路由与执行分离：orchestrator 仅分类与委派，不能编辑代码或运行测试
- 五层模型分层（TIER_ROUTER/REASONING/CODE/FAST/REVIEW），换 provider 只改一处配置
- 计划看板为仓库内文件（draft/in-progress/qa/complete），可在 Git 中审查与恢复
- 插件以 npm 包发布，运行时注册 16 个 agent、5 个命令、11 个 skill

## 适用场景

- 在 OpenCode CLI 中按成本将探索/实现/评审分配到不同价位的模型
- 多步骤编码任务中断后从 Git 看板恢复继续
- 对认证/加密等安全敏感变更强制走专项 security 评审

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A cost-aware, multi-agent workflow for OpenCode: one router agent that never writes code, and specialists that eac
> L49: - **Logical model tiers instead of hardcoded IDs.** Agents reference `{{TIER_ROUTER}}`, `{{TIER_REASONING}}`, `{{TI
> L86: `opencode-orchestrator-kit` is published on npm (`1.4.0`; later releases follow the steps in `CONTRIBUTING.md`). Op

## 星数曲线

```mermaid
xychart-beta
    title "NicoGenti/opencode-orchestrator-kit 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-15", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-04 10 → 2026-12-21 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `5c4d0db33a3a` · [字段定义](../../DATASET.md)*
