# VirtusLab/orca

⭐ 211 · Scala · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/VirtusLab/orca) · [官网](https://orca.virtuslab.com) · 组织维护

**让开发者为 AI 编码 agent 编排确定性工作流的 CLI 框架**

Orca 提供以 Scala 脚本程序化定义软件开发工作流的方式，由 AI agent 执行编码；格式化、提交、创建 PR 等机械步骤由普通脚本处理。内置 plan-implement-review 循环等 flow，可交互或 headless 运行；每个阶段完成即提交，流程中断后可从上次提交恢复。通过安装脚本写入 orca 可执行文件（自动引导 scala-cli），并支持以 skill 形式安装到 Claude Code、Pi、OpenCode、Codex 等 agent。定位为单开发者工作流工具，要求在沙箱环境中使用。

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

- 以 Scala 3 编写 flow 脚本，经 scala-cli 单命令运行
- 每阶段完成即提交，中断后可从上次提交恢复
- 内置 plan-implement-review 循环等开箱 flow
- 可作为 skill 安装到 Claude Code/Pi/OpenCode/Codex

## 适用场景

- 让 AI agent 按计划-实现-审查循环完成一次代码改动并在 GitHub 开 PR
- 强制要求 AI 生成代码必须经另一个 agent 审查
- 编排任意语言生态的开发任务并与编码 agent 协作

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Orca allows you to programmatically define software development workflows where
> L11: Orca comes with an `orca` cli and a skill, which can be used interactively by
> L27: Orca assumes that it has configured, logged-in access to Claude, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "VirtusLab/orca 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 198 --> 212
    line [199, 200, 201, 202, 204, 205, 206, 207, 209, 210, 211, 211]
```

2026-11-19 199 → 2026-12-18 211（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4a745494b981` · [字段定义](../../DATASET.md)*
