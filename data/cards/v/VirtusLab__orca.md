# VirtusLab/orca

⭐ 213 · Scala · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/VirtusLab/orca) · [官网](https://orca.virtuslab.com) · 组织维护

**用 Scala 脚本编排 AI agent 编码工作流的 CLI 工具**

Orca 让开发者以 Scala 3 编写软件开发工作流脚本，由 AI agent 执行编码任务；格式化、提交、开 PR 等机械步骤交给普通脚本处理。内置 plan-implement-review 循环等流程，提供 `orca` CLI 与可被 agent 调用的 skill。流程可断点续跑，从最后一次提交继续。需要预先配置好已登录的 agent CLI 后端及 `gh`/`git`。通过官方安装脚本安装，scala-cli 由安装器自动装好；单开发者工作流定位，团队场景指向 Visdom 平台。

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

- Scala 3 编写工作流脚本，经 scala-cli 单命令运行，依赖自动引导
- 内置 plan-implement-review 等流程，支持交互式与 headless 运行
- 流程可断点续跑：从中断前的最后一次提交继续
- 支持 Claude、Codex、OpenCode、Pi、Gemini、Grok Build 等后端

## 适用场景

- 让 AI 生成的代码强制经过另一个 agent 评审后合并
- 一条命令让 agent 完成规划、实现、评审并自动开 PR
- 长任务中断后从上次提交恢复继续执行

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Orca allows you to programmatically define software development workflows where
> L11: Orca comes with an `orca` cli and a skill, which can be used interactively by
> L27: Orca assumes that it has configured, logged-in access to Claude, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "VirtusLab/orca 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 201 --> 214
    line [202, 204, 205, 206, 207, 209, 210, 211, 212, 213, 213]
```

2026-11-23 202 → 2026-12-22 213（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2647ac177d51` · [字段定义](../../DATASET.md)*
