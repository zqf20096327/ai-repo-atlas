# saksham10arora-dotcom/ecx

⭐ 218 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/saksham10arora-dotcom/ecx) · [官网](https://claude.ai/plugins/id/2c8401dd-9c00-44a9-a6ad-5a3643bd47d3%40anthropic-plugin-directory?via=directory) · 个人维护

**给多个编码 agent 提供统一共享记忆与命令防护的工具**

ECX 为多个编码 agent（Claude Code、Codex、Cursor 等）提供共享记忆：所有 agent 读写同一个 Markdown 笔记库，互相可见最新消息，支持 agent 间邮件、MCP 接入与手机同步。在 Claude Code 中附带 danger guard，运行前检查每条 shell 命令。提供 Mac/Windows/Linux 桌面应用，也可通过 Claude Code 插件、Codex 插件或 install.sh 安装，全部本地运行；可选 qmd 关键词/向量搜索与基于 ChromDB+LightRAG+Ollama 的知识图谱检索。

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

- 多 agent 共享同一笔记库与 hot.md，跨 agent 接续任务
- Claude Code 的 danger guard 在每条 Bash 命令运行前检查
- 三级记忆检索：grep、qmd 关键词/向量搜索、知识图谱
- 桌面应用提供 Memory、Agent Room、Agent mail 与安装向导

## 适用场景

- 在一个 agent 开始任务、换另一个 agent 继续而不重复说明
- 拦截 Claude Code 中危险 shell 命令的执行
- 手机上访问笔记本电脑关闭时的 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: **One memory for every coding agent you use, plus a danger guard for Claude Code.**
> L26: Every agent you use reads the same notes folder (your vault) and the same `hot.md`, and sees the newest messages fr
> L79: Everything in the left column is free, local and in this repo. The app is optional.

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/ecx 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 147 --> 224
    line [153, 155, 156, 172, 189, 197, 218]
```

2026-12-21 153 → 2026-12-31 218（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `608851bcd8e3` · [字段定义](../../DATASET.md)*
