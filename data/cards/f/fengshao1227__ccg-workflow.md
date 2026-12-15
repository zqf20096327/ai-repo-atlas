# fengshao1227/ccg-workflow

⭐ 6,005 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/fengshao1227/ccg-workflow) · [官网](https://ccg.fengshao1227.com) · 个人维护 · 中文 README

**给开发者的 Claude Code 多模型协作工作流引擎**

基于 Claude Code 的工作流引擎：Claude 作为主编排者分析意图、按任务复杂度从 10 种内置策略中自动选择策略，并通过 Go 编译的 codeagent-wrapper 将工作分派给 Codex、Grok、Kimi Code 等外部模型做并行分析与评审。Hook 引擎每轮注入状态防止上下文丢失；任务系统提供持久化任务目录与质量门（安全/质量/文档校验）；支持独立技能安装、OpenCode worker（含 DeepSeek）与 DeepSeek Harness 内置插件形态。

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

- 10 种内置策略按任务类型与复杂度自动选择
- 4 个 Hook 脚本每轮注入状态，上下文可在 compaction 后存活
- 质量门命令：安全、质量、变更、模块检查与文档生成
- dsh-ccg 提供 7 个角色固定的委派工具，支持多模型面板与常驻队友

## 适用场景

- 用一条 /ccg:go 命令让多模型协作完成功能开发或调试
- 跨模型交叉评审代码与安全审计
- 持久化管理中大型任务的阶段、门禁与规格文档
- 在 DeepSeek Harness 中原生运行同一角色矩阵

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L98: **CCG is a workflow engine for Claude Code.** It turns Claude into a multi-model orchestrator — Claude stays in con
> L110: **Claude Code** is the lead orchestrator. It analyzes your intent, selects a strategy, and manages the entire work

## 星数曲线

```mermaid
xychart-beta
    title "fengshao1227/ccg-workflow 星数(近 21 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 5980 --> 6009
    line [5984, 5982, 5983, 5984, 5985, 5987, 5992, 5994, 5990, 5991, 5993, 5995, 5997, 5999, 5998, 6001, 6002, 6003, 6007, 6006, 6005]
```

2026-11-16 5,984 → 2026-12-15 6,005（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f5893c2881b9` · [字段定义](../../DATASET.md)*
