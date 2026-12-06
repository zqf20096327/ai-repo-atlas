# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 Codex、Claude Code 等 MCP 客户端提供上下文压缩与任务记忆**

以 MCP server 形式运行的任务记忆与上下文压缩工具：对用户交给它的历史记录按预算压缩，保留变更事实的最新值并附来源行，未确定的值标记 STATE?；笔记以 sqlite 存于本地 ~/.tomc。默认预算保留 80%（10K 内）至 60%（1M），不低于 1,024 token。限制包括：不缩减客户端自身的对话、短历史收益约 10–20%、基于词面匹配而非语义。提供 Claude Code 插件、Codex 安装器、源码部署与 Python API 四种接入方式，README 自述为 research preview。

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

- 变更事实仅返回最新值并附来源行，未确定值标记 STATE?
- 默认预算随历史长度滑动（80%→60%），含离线自测 144 题
- 支持 Claude Code 插件、Codex 安装器、任意 MCP 客户端与 Python API
- 本地 sqlite 存储，提供 forget_memory 与 erase-all 数据清除命令

## 适用场景

- 让 AI 助手在新会话中保留项目决策的最新版本
- 压缩长项目聊天历史以减少模型请求输入
- 在 Codex 与 Claude Code 之间共享已保存的任务笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L30: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-05", "2026-12-06"]
    y-axis "stars" 198 --> 271
    line [204, 264, 265, 265]
```

2026-11-06 204 → 2026-12-06 265（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `27a9dbc0ec49` · [字段定义](../../DATASET.md)*
