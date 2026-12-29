# swagatskalita092/fullproof-project-toolkit

⭐ 15 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/swagatskalita092/fullproof-project-toolkit) · 个人维护

**为开发者用 Claude 构建/审计面试作品集项目的技能包**

一组面向 Claude Code 的 15 个技能插件：autopilot 技能通过几轮提问确定项目想法后自动构建项目、做对抗性测试、验证并撰写文档，全程三次暂停供用户确认；project-self-audit 技能以陌生攻击者视角对已有项目做漏洞审计，每条发现附真实请求与输出。另含风险命名、分阶段构建、验证清单、案例撰写等七步流程文档。仅通过插件方式在本地副本上运行，审计对象须为用户自有或获授权的项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个自包含 SKILL.md 技能，可整体安装或按需复制单个技能
- project-self-audit 对已有项目做对抗性审计，每条发现附真实请求输出
- fullproof-autopilot 自动完成选idea、构建、攻击、验证、文档化并三次征求确认
- 附两个由 agent 构建并经人工复审的完整项目（OpsGate、Leaseward）作参考

## 适用场景

- 为求职准备经过对抗性验证、附工程日志的作品集项目
- 对已通过测试的个人项目做漏洞自查
- 按七步流程逐步完成从想法到简历条目的工程实践

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: **Finds the bugs your passing tests miss.** Claude skills that start your project, attack it the way a stranger wou
> L55: claude plugin marketplace add swagatskalita092/fullproof-project-toolkit
> L143: |`fullproof-autopilot`|You want a project picked, built, broken, verified, documented and committed, with three ch

## 星数曲线

```mermaid
xychart-beta
    title "swagatskalita092/fullproof-project-toolkit 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-29"]
    y-axis "stars" 5 --> 16
    line [6, 12, 14, 15, 15]
```

2026-12-21 6 → 2026-12-29 15（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0f638dd731c7` · [字段定义](../../DATASET.md)*
