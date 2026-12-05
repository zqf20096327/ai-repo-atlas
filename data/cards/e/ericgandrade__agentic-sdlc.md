# ericgandrade/agentic-sdlc

⭐ 114 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/ericgandrade/agentic-sdlc) · [官网](https://www.npmjs.com/package/agentic-sdlc-method) · 个人维护

**为使用 AI 编码智能体的团队提供覆盖 7 阶段的 AI 原生软件交付方法**

一套安装到 AI 编码工具中的技能/智能体方法论：13 个专职智能体（Scrum Master 协调）覆盖 Discover→Specify→Design→Build→Test→Release→Operate 七个生命周期阶段，23 个 Markdown 技能由工具按需加载。机制包括按变更规模与风险打分选择 Quick/Standard/Full 三条路径、4 个人工签核点、依赖无外部依赖的 Node 脚本（spec-lint、evidence、approval-check 等）做证据校验。无 Node 时方法仍以纯 Markdown 规则运行（prompt-only 模式）。面向与 AI 编码智能体协作的开发团队。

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

- 13 个专职智能体与 23 个技能，7 个生命周期阶段
- 按规模与风险打分选择 Quick/Standard/Full 三条路径
- 4 个具名人工签核点，签核绑定已批准版本的哈希
- 无依赖 Node 脚本做证据与流程校验，可回退 prompt-only 模式

## 适用场景

- 团队用 Claude Code/Copilot 等工具开发时引入阶段化流程与人工签核
- 按变更风险分级控制 AI 生成代码的审查与验证强度
- 为 AI 驱动的需求→发布流程留存证据链与回滚演练

## 场景标签

`工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L10:  The definitive approach to AI-native software engineering. Agent-driven, human-governed, evidence-verified. 13 spe
> L12: **A software delivery method for teams that build with AI coding agents.** Agents do the work, from the first spec 
> L140: Each agent works through skills: Markdown workflows your AI tool loads when they apply. You rarely call them by na

## 星数曲线

```mermaid
xychart-beta
    title "ericgandrade/agentic-sdlc 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 94 --> 115
    line [95, 108, 110, 113, 114, 114]
```

2026-11-26 95 → 2026-12-05 114（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a6726592a0a4` · [字段定义](../../DATASET.md)*
