# fainir/most-capable-agent-system-prompt

⭐ 895 · MIT · 推送 2026-12-04 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**让编码 Agent 自建自我改进 Agent 系统的系统提示词**

一份 MIT 许可、可复制粘贴的系统提示词（约 108 KiB），面向 Claude Code、Codex、Cursor 等编码 Agent 的使用者。粘贴后指示 Agent 检查工作区、搭建文件型项目操作系统（AGENTS.md/plan.md/tasks.md 等）、构建任务图、验证、记忆、eval 与自我改进闭环，支持包裹现有 Agent 的 harness 模式或基于 Agent SDK 的原生运行时模式。README 另含终端复制命令、首条消息/系统提示词/指令文件三种用法，并链接作者的其他产品（agent-harness、Plainer、Betterloop 等）与多个验证练习。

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

- 单文件系统提示词，通过终端 curl 命令复制
- BUILD ORDER 规定的任务图、验证、文件记忆、eval 与自我改进闭环
- 支持 harness-wrapper 与 native runtime 两种实现模式
- 兼容 Claude Code、Codex、Cursor、OpenHands 等多种 Agent

## 适用场景

- 让编码 Agent 搭建可跨会话延续的任务系统
- 为长期项目建立文件化的记忆与验证流程
- 在现有编码 Agent 外包裹控制面与 eval 机制

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L7: Left alone, most agent sessions forget everything between runs, call work done without checking it, and stall once a

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 13 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 878 --> 896
    line [879, 880, 881, 885, 887, 888, 889, 890, 889, 890, 891, 893, 895]
```

2026-10-31 879 → 2026-12-05 895（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d1bcfc72355e` · [字段定义](../../DATASET.md)*
