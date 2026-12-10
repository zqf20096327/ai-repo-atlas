# agent-sh/agentsys

⭐ 1,035 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/agent-sh/agentsys) · [官网](https://agent-sh.github.io/agentsys/) · 组织维护

**AI agent 编排运行时：接管代码之外的开发流程**

面向 Claude Code、OpenCode、Codex CLI、Cursor、Kiro 五个平台的 agent 编排系统，提供 11 个插件、5 个 agent 与 14 个 skill，组合成带阶段门控的结构化流水线；状态跨会话持久化，检测阶段用 regex/AST/静态分析，判断阶段才调用 LLM，并按 HIGH/MEDIUM/LOW 分级输出结论。agentsys 本身是插件市场与安装器，插件以独立仓库分发。运行依赖 Node 22+、gh、git 等。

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

- 带阶段门控与持久状态的 agent 编排流水线
- 确定性检测（regex/AST/静态分析）+ LLM 判断的分工设计
- 757 条规则的 agent 配置校验器 agnix（支持多平台配置文件与 SARIF 输出）
- /foreman 以 GitHub issue 为队列、无守护进程的多会话任务循环

## 适用场景

- 让 agent 自动处理 GitHub issue 队列直到合并落地
- 把用户的纠正固化为持久的禁止行为规则
- 在 CI 中对 SKILL.md、hooks 等 agent 配置做 lint 校验

## 场景标签

`编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A modular runtime and orchestration system for AI agents.
> L32: AI models can write code. That's not the hard part anymore. The hard part is everything around it - branch manageme
> L45: An agent orchestration system - 11 plugins, 5 agents, and 14 skills that compose into structured pipelines for soft

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agentsys 星数(近 18 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 1010 --> 1037
    line [1012, 1014, 1016, 1017, 1018, 1019, 1018, 1019, 1022, 1023, 1024, 1029, 1031, 1032, 1031, 1032, 1033, 1035]
```

2026-11-11 1,012 → 2026-12-10 1,035（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fc7b2cb12f13` · [字段定义](../../DATASET.md)*
