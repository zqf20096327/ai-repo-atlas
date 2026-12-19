# esneyder/atta

⭐ 8 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/esneyder/atta) · 个人维护

**给开发团队的 GitHub issue 多智能体自动开发流水线**

围绕 GitHub issue 的多智能体编码编排 CLI：给 issue 打上 `atta` 标签后，12 个角色化智能体（探察、规范、构建、审查、安全、裁决等）按轮次完成评估、规格、编码、测试、审查与合并前审批。状态机与合并、守卫、风险路由由无依赖的 Python 脚本层确定性地执行，不为提示词所动摇；按风险在 Haiku/Sonnet/Opus 间分派模型并做回退。需要 Python 3.10+、git、GitHub CLI 与 Claude Code 运行时，通过 pipx 从 git 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个角色化智能体协作：评估、规格、构建、审查、安全、驳回复核、裁决
- 脚本层状态机（Filtro/守卫/合并）与智能体判断分离，确定性执行
- 按风险×阶段的确定性模型路由（T0-T3：haiku/sonnet/opus）与配额回退
- 本地仪表盘（hormiguero）展示每轮耗时、模型与成本，job 可恢复

## 适用场景

- 让打标签的 issue 自动走完规格、编码、测试到 PR 合并的流程
- 在团队仓库中按代码风险自动增减审查者与模型档位
- 通过本地面板查看每个 job 的成本、轮次并向智能体回答问题

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L50: Atta separa tres capas: **GitHub** (issues, PR, labels), la **espina** (el CLI `atta`, en Python
> L51: sin dependencias, dueño de todo el estado) y los **agentes** de Claude Code, que solo leen archivos y
> L72: `~/.config/atta/watch.json` (`%APPDATA%\atta` en Windows). Runtime soportado: **Claude Code**; Pi

## 星数曲线

```mermaid
xychart-beta
    title "esneyder/atta 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-14 7 → 2026-12-19 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `25316ee8db27` · [字段定义](../../DATASET.md)*
