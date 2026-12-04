# fainir/most-capable-agent-system-prompt

⭐ 893 · MIT · 推送 2026-12-03 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**粘贴给编码代理的系统提示词，让它搭建自我改进的代理系统**

一个可复制粘贴的系统提示词文本（MIT 许可），面向使用 Claude Code、Codex、Cursor 等编码代理的用户。提示词指示代理搭建包含任务图、验证、文件记忆（AGENTS.md/plan.md/tasks.md 等）、评估与自我改进循环的代理系统，支持包裹现有代理（harness-wrapper 模式）或基于 agent SDK 从零构建两种路径。README 提供 curl 命令复制提示词、三种使用方式（首条消息/系统提示词/指令文件），并链接大量示例任务与作者的其他产品页面。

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

- 单文件提示词，curl 命令一键复制到剪贴板
- 三种接入方式：首条消息、系统提示词、CLAUDE.md/AGENTS.md 指令文件
- harness-wrapper 与 native runtime 两种实现路径可选
- 文件化项目协议使任何兼容代理可从文件夹续接工作

## 适用场景

- 让编码代理为团队搭建带验证与记忆的任务系统
- 在空仓库中快速引导代理开始长期项目
- 为多月的软件工程或数据分析工作建立可复用代理运行时

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L7: Left alone, most agent sessions forget everything between runs, call work done without checking it, and stall once a
> L57: 1. Copy the prompt: use the copy button on the code block under The Prompt, or the terminal command below.

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 12 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 878 --> 894
    line [879, 880, 881, 885, 887, 888, 889, 890, 889, 890, 891, 893]
```

2026-10-30 879 → 2026-12-04 893（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e3929f621f74` · [字段定义](../../DATASET.md)*
