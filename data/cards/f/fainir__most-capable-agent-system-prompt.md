# fainir/most-capable-agent-system-prompt

⭐ 901 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**一份可粘贴的系统提示词：让编码 agent 自建自我改进 agent 系统**

面向使用编码 agent 的用户提供的单条系统提示词文本，粘贴后指示 agent 搭建包含任务图、验证、文件记忆（AGENTS.md/plan.md/tasks.md 等）、evals、治理与自我改进循环的 agent 架构。MIT 许可，安装方式即复制提示词（终端 curl 命令）到空文件夹或现有仓库中的 agent。适用于能读写文件并运行命令的 agent。README 大量篇幅为作者产品的试用任务示例（Plainer、Betterloop 等验证练习），提示词本身要求 agent 从能力矩阵与实现契约起步按 BUILD ORDER 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条可复制的系统提示词，指示 agent 搭建任务图/验证/文件记忆/evals/自我改进循环
- 基于文件的项目操作系统使任意兼容 agent 可从文件夹接续工作
- 支持以 harness 包装现有 agent 或从零新建代码两种方式
- 提供 macOS/Linux 终端复制命令与 CSV 首个验证任务

## 适用场景

- 让 Claude Code/Codex/Cursor 搭建可持续跨会话工作的 agent 系统
- 为多月的自动化项目建立验证与记忆机制
- 快速复制提示词开展首个可验证任务练习

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L96: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 888 --> 902
    line [890, 889, 890, 891, 893, 895, 896, 898, 900, 901, 901]
```

2026-11-20 890 → 2026-12-19 901（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4f5ffd4579b7` · [字段定义](../../DATASET.md)*
