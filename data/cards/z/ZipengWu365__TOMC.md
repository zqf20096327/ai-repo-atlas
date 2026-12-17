# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**给 MCP 客户端提供任务记忆与上下文压缩的服务器**

一个 MCP 服务器与 Python 库：对用户提供的对话历史和已保存笔记做任务导向的上下文压缩（保留最新事实值并附来源行），并向 Codex、Claude Code、Cursor、TRAE、WorkBuddy 等 MCP 客户端提供记忆存取工具。数据存于本地 ~/.tomc/memory.sqlite3，可整库清除。作者自述为 research preview（v0.3.1），随附论文实验数据但论文尚未公开；仅压缩用户递交的历史，不缩短客户端当前会话；短历史（约 10K tokens 以下）收益有限，且基于词匹配，改写的更新可能漏检。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 压缩历史时保留变更事实的最新值并附来源行，漏检处以 STATE? 标记
- 支持 Claude Code 插件、Codex 安装器与任意 MCP 客户端的源码接入
- 记忆以 sqlite3 存于本地，提供 forget_memory 与 tomc erase-all 清除命令
- 提供离线自检（make reproduce）与逐条数据来源的证据清单

## 适用场景

- 在 Codex/Claude Code 中保留项目决策的最新版本，避免 AI 回退旧结论
- 长对话历史超预算时压缩输入 tokens
- 更换 AI 助手时在同一台机器上延续已保存的任务笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L13: **After installing, say to your assistant: "Try TOMC Memory".** In a terminal: `tomc try`.
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-05", "2026-12-17"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-18 264 → 2026-12-17 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `080ce1a45dfa` · [字段定义](../../DATASET.md)*
