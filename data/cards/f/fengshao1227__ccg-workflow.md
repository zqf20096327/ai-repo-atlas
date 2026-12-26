# fengshao1227/ccg-workflow

⭐ 6,008 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fengshao1227/ccg-workflow) · [官网](https://ccg.fengshao1227.com) · 个人维护 · 中文 README

**面向 Claude Code 用户的多模型协作工作流引擎**

CCG 是构建在 Claude Code 之上的工作流引擎：Claude 作为主编排器分析意图、按任务类型从 10 个内置策略中自动选择执行路径，并通过 Go 编写的 codeagent-wrapper 桥接 Codex、Grok、Kimi Code 等外部模型做并行分析与交叉评审。Hook 机制在每轮注入任务状态以在上下文压缩后保持不丢失；中高复杂度任务生成持久任务目录，内置质量门（安全/质量/文档同步检查）与 10 个领域、51 个知识文件按关键词自动注入。安装方式为 npx 一条命令，需 Node 环境。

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

- 10 个内置策略按任务复杂度自动选择，复杂任务启用外部模型双并行/交叉评审
- 4 个 Hook 脚本每轮注入任务状态，上下文压缩后不丢失
- 质量门命令：安全检查、>30 行变更质量检查、文档同步与模块结构检查
- 可独立安装技能目录（npx ccg-workflow skills …），并提供 dsh-ccg 在 DeepSeek Harness 内原生运行

## 适用场景

- 在 Claude Code 里一句话发起多模型协作的复杂功能开发
- 代码重构与安全审查时让多个模型交叉评审
- 长任务跨会话保持任务状态与项目上下文
- 按领域关键词自动注入架构/DevOps/前端等知识文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L110: **CCG is a workflow engine for Claude Code.** It turns Claude into a multi-model orchestrator — Claude stays in co
> L122: **Claude Code** is the lead orchestrator. It analyzes your intent, selects a strategy, and manages the entire work
> L156: 4 JavaScript hooks inject state into every Claude Code session:

## 星数曲线

```mermaid
xychart-beta
    title "fengshao1227/ccg-workflow 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5989 --> 6009
    line [5992, 5994, 5990, 5991, 5993, 5995, 5997, 5999, 5998, 6001, 6002, 6003, 6007, 6006, 6005, 6004, 6005, 6006, 6004, 6005, 6006, 6007, 6006, 6007, 6008]
```

2026-11-27 5,992 → 2026-12-26 6,008（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `da99875f8a04` · [字段定义](../../DATASET.md)*
