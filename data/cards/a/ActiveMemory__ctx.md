# ActiveMemory/ctx

⭐ 81 · HTML · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/ActiveMemory/ctx) · [官网](https://ctx.ist) · 组织维护

**为开发者跨会话持久化项目上下文的单二进制本地系统**

ctx 是一个基于文件、单二进制、本地优先的上下文管理系统，供 AI 编码助手在会话之间保存、结构化并恢复项目上下文：任务、决策与经验记录以文件状态形式存放在项目 .context/ 目录中，通过 PreToolUse hook 与 CLAUDE.md 等机制在会话启动时读取。可配合任何能读文件的 AI 工具使用，不绑定模型或厂商；要求项目目录含 .git/。安装方式为下载预编译二进制或 Go 源码编译，另提供知识库编辑工作流（kb topic）与文档站点 ctx.ist。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于文件的上下文持久化，跨会话保存任务、决策与经验
- 单二进制、本地运行，不依赖特定模型或厂商
- 与 Claude Code、Codex、OpenCode、Cursor、Aider 等工具的集成文档
- 提供知识库工作流（topic 页面、来源覆盖状态机、closeout/fold 机制）

## 适用场景

- AI 编码会话结束后保留架构决策，下次会话不再重复解释
- 让 AI 助手避免重复过去的错误，沿用已积累的经验
- 对研究项目、供应商规格分析、事后复盘做知识库化管理

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: A lightweight, file-based system that enables AI coding assistants to persist,
> L10: `ctx` works with **any AI tool** that can read files; no model or
> L56: `ctx` treats context as infrastructure:

## 星数曲线

```mermaid
xychart-beta
    title "ActiveMemory/ctx 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-23"]
    y-axis "stars" 78 --> 82
    line [80, 79, 80, 79, 80, 81, 81]
```

2026-11-24 80 → 2026-12-23 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2049c5414990` · [字段定义](../../DATASET.md)*
