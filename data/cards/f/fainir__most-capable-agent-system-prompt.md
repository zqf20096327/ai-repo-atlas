# fainir/most-capable-agent-system-prompt

⭐ 900 · Shell · MIT · 推送 2026-12-12 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**给编程 agent 用户的一段系统提示词，让 agent 自建自我改进系统**

一段可复制粘贴的系统提示词：粘贴给 Claude Code、Codex、Cursor 等编程 agent 后，指示其检视工作区、建立文件式项目操作系统（AGENTS.md、plan.md、tasks.md 等），并按 BUILD ORDER 构建任务图、验证、记忆、模型路由、审批与预算、评估 harness 和自我改进循环。通过终端 curl/awk 命令复制提示词，兼容支持读写文件和运行命令的 agent。README 另含大量演示任务示例与关联产品（Betterloop、Plainer、Handy AI、RegressGuard）的试用步骤。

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

- 单条复制粘贴的系统提示词，指导 agent 从零构建 agent 系统
- 文件式项目操作系统（AGENTS.md、plan.md、tasks.md、knowledge.md 等）支持任意兼容 agent 接续
- 覆盖任务图、验证、记忆、模型路由、审批预算与自我改进循环
- 提供 macOS/Linux 终端复制命令与离线 prompt 回归测试示例

## 适用场景

- 让编程 agent 为我的仓库搭一套可持久化、可验证的任务执行系统
- 让 agent 会话之间保留记忆并持续从任务中学习
- 在空文件夹或现有仓库里启动一个自我改进的自动化工作流

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L84: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me
> L90: curl -fsSL https://raw.githubusercontent.com/fainir/most-capable-agent-system-prompt/main/README.md | awk '/^```tex

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 888 --> 901
    line [889, 890, 889, 890, 891, 893, 895, 896, 898, 900, 900]
```

2026-11-15 889 → 2026-12-14 900（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `af98896e6878` · [字段定义](../../DATASET.md)*
