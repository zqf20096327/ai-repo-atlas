# fainir/most-capable-agent-system-prompt

⭐ 900 · Shell · MIT · 推送 2026-12-12 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**让编码 Agent 自建自我改进型代理系统的系统提示词**

一段可复制粘贴的系统提示词，面向使用 Claude Code、Codex、Cursor 等编码 Agent 的用户：粘贴后指示 Agent 检查工作区、建立基于文件的文件系统（AGENTS.md、tasks.md 等）、构建任务图、验证、记忆、评估与自我改进循环，目标是一个可跨软件工程、科研、数据分析、自动化等场景持续工作的代理系统。以 MIT 许可发布，README 另含大量关联产品（Betterloop、Plainer 等）的验证练习与付费服务说明。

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

- 通过粘贴提示词让 Agent 按 BUILD ORDER 顺序构建代理系统
- 文件型项目操作系统，任意兼容 Agent 可从文件夹接续工作
- 支持 Claude Code、Codex、Cursor、OpenHands、Claude Agent SDK 等多种 Agent
- 首个里程碑为端到端闭环：目标→任务图→执行→验证→记忆更新

## 适用场景

- 为自己的编码 Agent 搭建跨会话记忆与验证机制
- 让 Agent 系统在多月的长期项目中保持可续接
- 建立带评估与治理的自动化工作流

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L11: Left alone, most agent sessions forget everything between runs, call work done without checking it, and stall once 
> L82: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 888 --> 901
    line [889, 890, 889, 890, 891, 893, 895, 896, 898, 900, 900]
```

2026-11-14 889 → 2026-12-13 900（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `6389a9a7f4e9` · [字段定义](../../DATASET.md)*
