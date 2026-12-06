# fainir/most-capable-agent-system-prompt

⭐ 895 · MIT · 推送 2026-12-05 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**给编码 agent 用户的系统提示词：让其自建可自我改进的 agent 系统**

一段可复制粘贴的系统提示词（MIT 许可），面向使用 Claude Code、Codex、Cursor 等编码 agent 的用户。粘贴后指示 agent 为通用计算机工作搭建带任务图、验证闭环、文件式记忆、evals、治理与自我改进循环的 agent 系统，可包装现有 agent 或从零构建。提供终端命令复制提示词，README 含快速开始与使用方式说明；另提示 agent-harness 包可作为现成替代起点。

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

- 一段提示词指导 agent 搭建任务图、验证、文件记忆、evals 与自我改进循环
- 通过 AGENTS.md 等文件式项目操作系统使任意兼容 agent 可从文件夹接续工作
- 提供 macOS/Linux 终端命令一键复制提示词
- 支持作为首条消息或通过 --append-system-prompt-file 作为系统提示使用

## 适用场景

- 让编码 agent 为我的工作流搭建可持续运行的 agent 系统
- 作为新会话的首条消息来初始化长期项目的 harness
- 让多个兼容 agent 通过共享项目文件接续同一任务

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L11: Left alone, most agent sessions forget everything between runs, call work done without checking it, and stall once 
> L66: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 13 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 879 --> 896
    line [880, 881, 885, 887, 888, 889, 890, 889, 890, 891, 893, 895, 895]
```

2026-11-01 880 → 2026-12-06 895（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4c4b4eb47566` · [字段定义](../../DATASET.md)*
