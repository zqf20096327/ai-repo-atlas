# Windy3f3f3f3f/claude-code-from-scratch

⭐ 2,855 · HTML · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Windy3f3f3f3f/claude-code-from-scratch) · [官网](https://windy3f3f3f3f.github.io/claude-code-from-scratch/#/) · 个人维护 · 中文 README

**用约5000行代码从零复现 Claude Code 核心架构的分步教程**

以教程形式从零复现 Claude Code 的核心架构：TypeScript 与 Python 双版本各约 5000 行，覆盖 Agent Loop、13 个工具、4 层上下文压缩、语义记忆召回、技能系统、多 Agent 与 MCP 集成，共 13 章内容。每章代码可一条命令运行且无需 API key（本地 mock 模型驱动），加 --live 可连真实模型。面向想理解 coding agent 工作原理的开发者，参照 Claude Code 公开可观察行为逐章做架构对照。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TypeScript/Python 双版本实现，约 5000 行代码、13 章分步教程
- 每章代码可一条命令运行，默认本地 mock 模型无需 API key
- 覆盖 13 个工具、4 层上下文压缩、记忆召回、多 Agent 与 MCP 集成
- 支持 Anthropic 与 OpenAI 兼容两种后端格式

## 适用场景

- 想从零理解 coding agent 内部机制的开发者学习材料
- 对照 Claude Code 架构逐章阅读可运行的实现代码
- 在此基础上改造实验自己的 agent 功能

## 场景标签

`教程课程` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: 本项目用 **约 5000 行代码**（TypeScript 和 Python 两个版本分别写），从零手写 Claude Code 的核心：Agent Loop、13 个工具（含并行执行 + 流式早期启动）、4 层上下文压缩、语义
> L26: 这不是 demo，是一份**分步教程**——13 章内容，跟着动手写几千行代码，从零理解一个 Coding Agent 的工作原理。而且每个代码章都能一条命令跑起来、不用 API key（见下方「每章代码都能跑」一节）。读完你就理
> L55: 13 章内容，分两个阶段——先构建一个可用的 Coding Agent，再逐步添加进阶能力。每章都贴能跑的真实代码 + 与 Claude Code 的架构对照：

## 星数曲线

```mermaid
xychart-beta
    title "Windy3f3f3f3f/claude-code-from-scratch 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 2787 --> 2861
    line [2793, 2821, 2822, 2829, 2830, 2832, 2834, 2837, 2841, 2843, 2844, 2845, 2847, 2849, 2851, 2853, 2852, 2853, 2855]
```

2026-11-07 2,793 → 2026-12-07 2,855（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `4d2a5c2772d6` · [字段定义](../../DATASET.md)*
