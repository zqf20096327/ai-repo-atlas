# ericgandrade/agentic-sdlc

⭐ 108 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ericgandrade/agentic-sdlc) · [官网](https://www.npmjs.com/package/agentic-sdlc-method) · 个人维护

**面向 AI 编码团队的多阶段 agent 软件交付方法与技能包**

一套 AI 原生软件交付方法：13 个专职 agent 由 Scrum Master 协调，按 Discover 到 Operate 的 7 个生命周期阶段推进，23 个 Markdown 技能由 AI 工具按需加载。每次变更由 Analyst 按 S/R 评分走 Quick/Standard/Full 三条路径，设置 4 处人工签核，以新证据验证完成。规则由无依赖 Node 脚本（195 个自动测试）在 CI 中强制执行；无 Node 时退化为 prompt-only。MIT 许可，通过 npx/git clone 安装到 8 种 AI 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个专职 agent 按 7 阶段协调，Scrum Master 分派任务
- 4 处人工签核绑定已批准版本的哈希，沉默不视为批准
- Quick/Standard/Full 三条路径按变更规模与风险选择
- 无依赖 Node 脚本（195 个自动测试）支撑 CI 强制检查

## 适用场景

- 团队用 AI 编码 agent 交付软件时补充规格、验证与审批流程
- 按变更规模与风险自动选择轻量或完整的流程路径
- 在 CI 中固化 lint/测试/覆盖率门禁与回滚演练

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10:  The definitive approach to AI-native software engineering. Agent-driven, human-governed, evidence-verified. 13 spe
> L12: **A software delivery method for teams that build with AI coding agents.** Agents do the work, from the first spec 
> L33: This installs the skills into every supported AI tool it finds on your machine. For other options, open the section

## 星数曲线

```mermaid
xychart-beta
    title "ericgandrade/agentic-sdlc 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-11-29"]
    y-axis "stars" 94 --> 109
    line [95, 108]
```

2026-11-26 95 → 2026-11-29 108（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3d10747b81c7` · [字段定义](../../DATASET.md)*
