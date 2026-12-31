# jdonohoo/vern-bot

⭐ 15 · Go · MIT · 推送 2026-11-15 · [GitHub](https://github.com/jdonohoo/vern-bot) · 个人维护

**多 LLM 编排的终端发现流水线，输出任务化方案**

以 Claude Code 插件或独立终端应用（Go 编写，含 TUI）运行的 AI 发现流水线工具：输入一个想法，多个 LLM CLI 与 17 个预设人格（persona）依次分析并争论，最终合并为拆分成任务的综合方案。核心机制包括 VernHole 议会分级头脑风暴、Oracle 汇总、Historian 大上下文索引、失败容忍（超时/重试/断点续跑）、LLM 回退模式配置。要求至少安装一个 LLM CLI（claude/codex/agy/grok）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个预设人格命令，按任务类型选择模型与分析风格
- 5 步/7 步多 LLM 发现流水线，输出拆分为任务的方案
- 失败容忍：20 分钟超时、自动重试、--resume-from 断点续跑
- 支持 Claude Code 插件与独立 TUI/CLI 两种运行方式

## 适用场景

- 把一个产品想法跑过多模型分析得到任务化实施计划
- 让多个人格对架构决策（如 monolith vs microservices）进行议会式辩论
- 把大量输入文件索引成结构化概念图作为流水线上下文

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: AI discovery pipelines with personality disorders. Multi-LLM orchestration, competing AI personas, VernHole council
> L13: Runs as a **Claude Code plugin** or a **standalone terminal app** that drives the LLM CLIs you already have: Claude
> L148: **Required:** At least one LLM CLI installed — `claude`, `codex`, `agy` (Antigravity CLI, which replaced the Gemin

## 星数曲线

```mermaid
xychart-beta
    title "jdonohoo/vern-bot 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `94712f5834f2` · [字段定义](../../DATASET.md)*
