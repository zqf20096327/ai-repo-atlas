# fainir/most-capable-agent-system-prompt

⭐ 896 · MIT · 推送 2026-12-06 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**给编程 agent 用户的系统提示词：让 agent 自建自我改进系统**

一段可复制粘贴的系统提示词（MIT 许可），面向使用 Claude Code、Codex、Cursor 等编程 agent 的用户。粘贴后指示 agent 为通用计算机工作搭建一套带文件记忆（AGENTS.md、tasks.md 等）、任务图、验证闭环、eval 与自我改进循环的 agent 系统，可作为现有 agent 的 harness 包装或从零构建。Quick start 提供终端命令复制提示词，并给出 CSV 清理、SQL 报告核查等首个验证任务示例；README 还包含作者其他产品（Plainer、Betterloop 等）的大量试用指引。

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

- 单条系统提示词，指示 agent 搭建任务图、验证、文件记忆、eval 与自我改进循环
- 以文件为基础的项目操作系统（AGENTS.md、plan.md、tasks.md 等），兼容 agent 可从文件夹续接
- 提供 macOS/Linux 终端命令一键复制提示词
- 附带首个闭环任务示例（CSV 清理、SQL 报告核查等）

## 适用场景

- 让我的编程 agent 在项目里建立可跨会话延续的任务与记忆体系
- 为 agent 长期任务加验证环节，避免未核实就宣布完成
- 从零引导搭建一个持续自我改进的 agent 系统

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L68: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 880 --> 897
    line [881, 885, 887, 888, 889, 890, 889, 890, 891, 893, 895, 896]
```

2026-11-02 881 → 2026-12-07 896（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c7f0ac3beb9b` · [字段定义](../../DATASET.md)*
