# saksham10arora-dotcom/ecx

⭐ 197 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/saksham10arora-dotcom/ecx) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护 · 中文 README

**为 Claude Code、Codex 等编码 agent 提供统一共享记忆**

面向同时使用多个编码 agent 的开发者：所有 agent 读写同一个 Markdown 笔记库（vault），配合 hot.md 与 agent-sync 让一个会话的信息对其他 agent 可见。提供 Claude Code 每条 shell 命令的 danger guard、agent 间邮件、桌面应用（Mac/Windows/Linux）中的记忆页与 Agent Room 多 agent 协作，以及三级检索（grep/关键词/向量+知识图谱）。核心路径免费、本地运行，桌面应用可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 共享同一笔记库与 hot.md，跨会话接力任务
- Claude Code 每条 Bash 命令的 danger guard 检查
- Agent Room：Claude/Codex/Antigravity/OpenCode 分别起草并互相校验
- 三级记忆检索，高级档含 ChromDB/LightRAG 知识图谱

## 适用场景

- 在一个 agent 开始任务、换另一个继续而无需重复说明
- 给 Claude Code 加一道 shell 命令安全检查
- 笔记本合上时用手机继续访问 agent 笔记

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L22: **One memory for every coding agent you use, plus a danger guard for Claude Code.**
> L26: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr
> L79: Everything in the left column is free, local and in this repo. The app is optional.

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/ecx 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 150 --> 192
    line [153, 155, 156, 172, 189]
```

2026-12-21 153 → 2026-12-27 189（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d5e3385dcc5e` · [字段定义](../../DATASET.md)*
