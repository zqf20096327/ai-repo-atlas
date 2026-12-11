# gsVAM/SuperEGM

⭐ 22 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/gsVAM/SuperEGM) · 组织维护

**把 Claude Code 变成 AI 工程团队的插件：从创意到可合并 PR**

SuperEGM 是一个 Claude Code 插件，将仓库中的开发流程组织为多 agent 协作：头脑风暴产出书面 spec，由无上下文的隔离 reviewer 会话审查，拆分为 GitHub issue，并由各自独立分支上的 builder 以测试优先方式并行开发、各自开 PR；每个 PR 再由 foreman 会话对照 spec 与 CI 复审。设计上区分长记忆的 elephant 会话与零上下文的 goldfish 会话，调度记录带隔离证据，人类是唯一可执行合并的角色。要求 Claude Code、git、gh CLI、python3 及带 CI 的自有仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- elephant/goldfish 双会话机制：长记忆会话与零上下文审查/构建会话分离
- 隔离以记录而非假设：dispatch 记录 goldfish 报告的上下文暴露状态
- 仓库规则文件按 blob sha 冻结并在每次调度中记录版本
- 仓库 ruleset 限制所有 agent 身份不得触碰基础分支，仅人类可合并

## 适用场景

- 在个人 GitHub 仓库中用多 agent 流水线从想法走到可审查 PR
- 让无上下文的独立会话审查 AI 产出的设计文档
- 并行处理拆分后的多个工作单元并逐一复审

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11:  A Claude Code plugin
> L16: SuperEGM turns Claude Code into a small, disciplined software team that works in your GitHub repository. You descri
> L22: **You need** Claude Code, `git`, the GitHub CLI (`gh`) logged in, `python3`, and a GitHub repository you own with C

## 星数曲线

```mermaid
xychart-beta
    title "gsVAM/SuperEGM 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 23
    line [3, 18, 19, 20, 21, 22, 22]
```

2026-12-02 3 → 2026-12-11 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b298a62bddaa` · [字段定义](../../DATASET.md)*
