# VirtusLab/orca

⭐ 229 · Scala · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/VirtusLab/orca) · [官网](https://orca.virtuslab.com) · 组织维护

**用 Scala 脚本编排 AI 编码代理的开发工作流工具**

Orca 以编程方式定义由 AI 代理执行编码的软件开发工作流：流程脚本用 Scala 编写，通过 scala-cli 一条命令运行，安装器自动完成引导无需其他依赖。内置 plan-implement-review 等循环流程，每个阶段完成即提交、中断后可从上次提交恢复续跑，并自动创建分支与 PR。面向单开发者工作流，另提供可被 Claude Code、Pi、OpenCode 等代理调用的 skill；建议在沙箱环境中运行。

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

- Scala 编写的可恢复开发流程，阶段提交、断点续跑
- 内置 plan-implement-review 循环等开箱流程
- 提供 CLI 与 skill，可交互或 headless 运行，可被编码代理委托调用
- 支持 Claude、Codex、OpenCode、Gemini、Grok Build 等多种后端代理

## 适用场景

- 以代码形式固化'实现后必须经另一代理审查'的流程
- 非交互式一行命令让代理完成计划-实现-审查并开 PR
- 中断后的编码任务从上次提交继续

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Orca allows you to programmatically define software development workflows where
> L16: Orca flow scripts are written in Scala, and can be run with a single command
> L27: Orca assumes that it has configured, logged-in access to Claude, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "VirtusLab/orca 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 202 --> 230
    line [204, 205, 206, 207, 209, 210, 211, 212, 213, 216, 226, 227, 228, 228]
```

2026-12-04 204 → 2027-01-02 228（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f6a72531f6da` · [字段定义](../../DATASET.md)*
