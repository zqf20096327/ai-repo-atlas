# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP AI 编码客户端提供上下文压缩与任务记忆的服务器**

以 MCP server 形式运行的任务记忆与上下文压缩工具：从用户提供的项目历史中提取已变更事实的最新值并附出处行，提供 prepare_context 与 recall_memory 等接口；笔记以 SQLite 存于本机，可离线复现评测（make reproduce）。通过 Claude Code 插件市场、Codex 安装包或源码方式接入任意 MCP 客户端。限制：不缩小客户端自身正在进行的会话，约 10K token 以下历史收益有限，匹配基于词语而非语义。论文尚未公开，Cursor/TRAE/WorkBuddy 等客户端未在真机核验。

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

- 任务导向的上下文压缩：保留变更事实的最新值并附来源行
- 任务记忆以 SQLite 存于本机（~/.tomc/memory.sqlite3），支持逐条或全量删除
- 离线自评测可复现（make reproduce），证据页列出样本量与负结果
- 支持 Claude Code/Codex 插件安装及任意 MCP 客户端源码接入

## 适用场景

- 在 Codex/Claude Code 中免去向新会话重复解释项目背景
- 长项目历史中只取关键决策的最新版本送入模型
- 跨客户端迁移并保留已保存的任务笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L70: prepared = prepare_context(history, task)

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-05", "2026-12-19"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-20 264 → 2026-12-19 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1df1e7a55c5b` · [字段定义](../../DATASET.md)*
