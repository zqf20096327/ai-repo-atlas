# fengshao1227/ccg-workflow

⭐ 6,007 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/fengshao1227/ccg-workflow) · [官网](https://ccg.fengshao1227.com) · 个人维护 · 中文 README

**Claude Code 多模型编排工作流引擎，按任务自动调度外部模型协作**

以 Claude Code 为主编排器的多模型工作流引擎：分析任务意图后从 10 个内置策略中自动选择执行路径，通过 Go 二进制桥（codeagent-wrapper）把代码实现、审查、调试等工作分派给 Codex、Grok、Kimi Code 等外部模型并行处理。Hook Engine 每轮注入状态使上下文在压缩后仍保留；中等以上复杂度任务生成持久化任务目录；内置安全/质量检查门与 10 个领域、51 个知识文件的自动注入。以 npm 包分发，支持独立技能安装与 DeepSeek Harness 内置运行模式。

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

- 一条 /ccg:go 命令自动分析意图并从 10 个策略中选择执行路径
- Hook Engine（4 个 JS 脚本）每轮注入状态，上下文在压缩后保留
- 质量门覆盖安全审查、30 行以上变更质量检查与文档自动生成
- dsh-ccg 以插件形式内置于本包，可在 DeepSeek Harness 中原生运行同一角色矩阵

## 适用场景

- 复杂多功能模块开发任务需要多模型并行协作与交叉审查
- 长会话开发中防止任务上下文在压缩后丢失
- 按变更规模自动触发安全与质量检查门

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L110: **CCG is a workflow engine for Claude Code.** It turns Claude into a multi-model orchestrator — Claude stays in co
> L122: **Claude Code** is the lead orchestrator. It analyzes your intent, selects a strategy, and manages the entire work
> L133: ## 10 Built-in Strategies

## 星数曲线

```mermaid
xychart-beta
    title "fengshao1227/ccg-workflow 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 5989 --> 6009
    line [5994, 5990, 5991, 5993, 5995, 5997, 5999, 5998, 6001, 6002, 6003, 6007, 6006, 6005, 6004, 6005, 6006, 6004, 6005, 6006, 6007, 6006, 6007, 6008, 6008]
```

2026-11-28 5,994 → 2026-12-27 6,008（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7a065f5e8f96` · [字段定义](../../DATASET.md)*
