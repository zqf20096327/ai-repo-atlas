# fengshao1227/ccg-workflow

⭐ 6,001 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/fengshao1227/ccg-workflow) · [官网](https://ccg.fengshao1227.com) · 个人维护 · 中文 README

**开发者的 Claude Code 多模型协作工作流引擎**

面向使用 Claude Code 的开发者，将 Claude 变为多模型编排器：通过 Hook 引擎在每轮注入任务状态，经 Go 二进制桥（codeagent-wrapper）把专项工作分派给 Codex、Grok、Kimi Code 等外部模型。内置 10 种按任务类型自动选择的策略、持久化任务目录、质量门命令与 10 个领域共 61 个知识文件；支持独立技能安装与 DeepSeek Harness 集成。通过 npm/npx 安装。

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
- Hook 引擎每轮注入状态，上下文在压缩后存活
- 质量门命令：安全、质量、变更、模块检查与文档生成
- 支持 OpenCode worker 配置 DeepSeek 等自定义模型

## 适用场景

- 在 Claude Code 中把复杂特性任务分派给多个模型并行分析与评审
- 为代码任务保留持久化生命周期目录与门禁检查
- 模型面板让多个模型对同一任务独立作答并排展示

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L98: **CCG is a workflow engine for Claude Code.** It turns Claude into a multi-model orchestrator — Claude stays in con
> L110: **Claude Code** is the lead orchestrator. It analyzes your intent, selects a strategy, and manages the entire work

## 星数曲线

```mermaid
xychart-beta
    title "fengshao1227/ccg-workflow 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5975 --> 6001
    line [5977, 5979, 5982, 5986, 5985, 5984, 5982, 5983, 5984, 5985, 5987, 5992, 5994, 5990, 5991, 5993, 5995, 5997, 5999, 5998, 5998]
```

2026-11-08 5,977 → 2026-12-08 5,998（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f0b61a670c6e` · [字段定义](../../DATASET.md)*
