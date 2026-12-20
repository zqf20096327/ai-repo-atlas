# dean0x/devflow

⭐ 23 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/dean0x/devflow) · [官网](https://dean0x.github.io/x/devflow/) · 个人维护

**为开发者围绕 Claude Code 搭建的多智能体工程编排层**

Devflow 是一个安装于 Claude Code 之上的元编排框架（meta-harness）：在会话启动时注入章程，将主会话变为编排者，向 23 个专职 agent（按 Opus/Sonnet/Haiku 分配模型）分发任务；提供最多 20 个并行审查 agent、可开关的工作记忆（8KB 上限）、自动沉淀决策与陷阱的 curation 机制、按插件装配的 42 个技能与 13 条工程规则、六种合规框架引用，以及显示配额与成本的 HUD。要求 Node.js 22+，通过 npx 安装初始化，MIT 许可。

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

- 23 个内置 agent 与最多 20 个并行审查 agent，含严重度与置信度评分
- 工作记忆、决策/陷阱自动沉淀、按功能领域的 KNOWLEDGE.md 知识库
- 42 个技能基于 200+ 专家来源（OWASP、Parnas、Beck 等），支持 shadow 覆盖
- 内置 GDPR/HIPAA/PCI DSS/SOC 2/ISO 27001/SOX 合规审查与安全 deny list

## 适用场景

- 让多个专职 agent 按流水线协作完成功能开发与审查
- 团队通过 git 共享功能知识库、命名规范与合规证据策略
- 接入 GitHub/Jira/Linear 统一管理 issue 流程
- 在 HUD 中查看模型配额、成本与用量预测

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A meta-harness for Claude Code.** Claude Code gives you one brilliant engineer. Devflow installs the engineering o
> L32: **Ambient orchestration.** Your main session becomes the tech lead: a charter injected at session start turns it in

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/devflow 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-20"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-21 21 → 2026-12-20 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ba3464bf6c30` · [字段定义](../../DATASET.md)*
