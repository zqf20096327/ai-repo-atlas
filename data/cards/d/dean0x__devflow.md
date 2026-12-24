# dean0x/devflow

⭐ 23 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dean0x/devflow) · [官网](https://dean0x.github.io/x/devflow/) · 个人维护

**给 Claude Code 装上组织化开发流程的元框架**

面向使用 Claude Code 的开发者，安装一套围绕其运行的开发组织：编排器、23 个专职 agent（按 Opus/Sonnet/Haiku 分配模型）、最多 20 个并行 Review agent、跨会话工作记忆、决策与陷阱记录、基于 OKF 格式的团队知识库、13 条常驻工程规则与 42 个技能。合规模块内置 GDPR、HIPAA 等 6 种框架；issue 跟踪支持 GitHub、Jira、Linear。多数功能默认关闭，经 devflow init 开启；通过 npx 安装，要求 Node.js 22+。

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

- 23 个专职 agent 与编排器，模型按 Opus/Sonnet/Haiku 分工
- 最多 20 个并行 Review agent，覆盖安全、架构、性能等维度
- 工作记忆、决策/陷阱记录与团队知识库（OKF v0.3 格式）跨会话持久化
- HUD 显示上下文用量、成本与配额；合规覆盖 GDPR/HIPAA/PCI DSS/SOC 2/ISO 27001/SOX

## 适用场景

- 让多个专职 agent 分工协作完成一个功能从计划到发布的流程
- 团队通过 Git 共享编码模式、约定与踩坑记录
- 对涉及受监管数据的代码自动触发合规审查
- 在 HUD 上监控模型用量与配额重置时间

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A meta-harness for Claude Code.** Claude Code gives you one brilliant engineer. Devflow installs the engineering o
> L34: **A staffed agent roster.** Devflow ships 23 agents with model assignments: Opus for analysis, Sonnet for execution

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/devflow 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-25 21 → 2026-12-24 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3f8a2bdf5da8` · [字段定义](../../DATASET.md)*
