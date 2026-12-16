# fainir/most-capable-agent-system-prompt

⭐ 900 · Shell · MIT · 推送 2026-12-15 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**一份系统提示词：让编码 agent 为你搭建自改进 agent 系统**

提供一段可复制粘贴的系统提示词，面向使用 Claude Code、Codex、Cursor 等编码 agent 的用户。粘贴后，agent 按提示词中的架构与操作规程开始构建一套持久的自改进 agent 系统：任务图、验证闭环、基于文件的记忆（AGENTS.md/plan.md/tasks.md 等）、evals、治理与自改进循环，可作为现有 agent 的 harness 包装或从零写代码。安装方式为复制提示词或终端命令拷贝到剪贴板；另提供免费预发布网站检查演示与付费 setup review 服务。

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

- 复制粘贴式分发：README 内嵌提示词，附带 curl+pbcopy/xclip/wl-copy 一键复制命令
- 指导 agent 搭建文件式项目操作系统（AGENTS.md、plan.md、tasks.md 等）与验证、eval、自改进机制
- 兼容 Claude Code、Codex、Cursor、OpenHands 等可读写文件并执行命令的 agent
- 提供免费网站预发布检查 demo 与每周复查邮件服务

## 适用场景

- 让我的编码 agent 搭建一套可跨会话延续的记忆与验证体系
- 在现有仓库中为 agent 安装 harness 式包装
- 用示例工作流 brief 快速验证 agent 是否能闭环完成任务

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L88: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16"]
    y-axis "stars" 888 --> 901
    line [890, 889, 890, 891, 893, 895, 896, 898, 900, 900]
```

2026-11-17 890 → 2026-12-16 900（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e3b4914e6bf2` · [字段定义](../../DATASET.md)*
