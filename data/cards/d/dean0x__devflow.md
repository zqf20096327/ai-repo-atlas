# dean0x/devflow

⭐ 23 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dean0x/devflow) · [官网](https://dean0x.github.io/x/devflow/) · 个人维护

**给 Claude Code 加编排、记忆与审查团队的 meta-harness**

面向 Claude Code 用户的开发流程编排层：安装后提供 23 个专职 agent（按 Opus/Sonnet/Haiku 分配模型）、最多 20 个并行 Review agent、跨会话工作记忆、决策沉淀（curation）、OKF v0.3 格式的团队知识库、13 条常驻工程规则与 42 个技能（200+ 来源）。支持 GitHub/Jira/Linear 三种 issue tracker，内置 GDPR/HIPAA 等 6 种合规框架审查。环境编排、工作记忆、curation 默认关闭，需 devflow init 显式开启。要求 Node.js 22+，通过 npx 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个专职 agent 与最多 20 个并行 Review agent（含 severity 与置信度评分）
- 跨重启与 /clear 的工作记忆（8KB 上限，默认关闭）
- 42 个技能、20 个插件按需安装，支持 shadowing 覆盖
- 内置 GDPR/HIPAA/PCI DSS/SOC 2/ISO 27001/SOX 合规审查

## 适用场景

- 用 Claude Code 时希望多 agent 分工与自动代码审查
- 团队需要跨会话保留决策记录与工程知识库
- 项目涉及合规场景需要自动触发合规审查

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A meta-harness for Claude Code.** Claude Code gives you one brilliant engineer. Devflow installs the engineering o
> L34: **A staffed agent roster.** Devflow ships 23 agents with model assignments: Opus for analysis, Sonnet for execution

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/devflow 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-27 21 → 2026-12-26 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `494d69a94ff7` · [字段定义](../../DATASET.md)*
