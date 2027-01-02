# saksham10arora-dotcom/ecx

⭐ 217 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/saksham10arora-dotcom/ecx) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护

**为 Claude Code/Codex 等编码 agent 提供共享记忆库与危险命令防护**

ECX 是面向编码 agent 的共享记忆与协作工具：所有接入的 agent 读写同一个 Markdown 笔记库（vault）与 hot.md，从而跨 agent 传递任务上下文。核心机制包括启动时的记忆加载钩子、agent 间的消息（agent mail）、Claude Code 中对每条 shell 命令的前置检查（danger guard），以及可选的 qmd 检索（keyword/向量/知识图谱三级）。提供 Mac/Windows/Linux 桌面应用与纯终端两条路径；仓库本身为 Bash/Python 脚本，需 git、Python 3.9+ 且至少装有一个受支持的 agent。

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

- 多 agent 共享同一 vault 记忆，支持跨 agent 任务交接
- Claude Code 危险命令前置检查（danger guard）
- agent mail 消息互通与桌面端 Agent Room 多 agent 协作页
- 三级记忆检索：grep / qmd 关键词 / 语义+知识图谱（Ollama）

## 适用场景

- 在多个编码 agent 之间共享项目上下文，避免重复说明
- 拦截 Claude Code 中高风险的 shell 命令
- 通过手机（git 同步的 vault）在合盖状态下访问 agent 记忆
- 让多个 agent 对同一目标分工起草与互查

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L22: **One memory for every coding agent you use, plus a danger guard for Claude Code.**
> L26: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr
> L79: Everything in the left column is free, local and in this repo. The app is optional.

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/ecx 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 147 --> 224
    line [153, 155, 156, 172, 189, 197, 218, 217, 217]
```

2026-12-21 153 → 2027-01-02 217（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9b40ab715cc3` · [字段定义](../../DATASET.md)*
