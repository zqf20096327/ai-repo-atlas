# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 客户端提供 CPU 上下文压缩与任务记忆的服务器**

TOMC Memory 是一个面向 Codex、Claude Code、Cursor、TRAE、WorkBuddy 等 MCP 客户端的上下文压缩与任务记忆工具。核心机制是对用户交给它的历史对话做基于词匹配的压缩，保留变化事实的最新值并附来源行，存档写入本地 ~/.tomc/memory.sqlite3。它不压缩助手当前会话，短历史收益有限，改写型更新可能漏检。通过 Claude Code 插件市场、Codex 安装包或源码部署为 MCP 服务器，提供 Python API（prepare_context）与 tomc CLI（doctor/try/erase-all）。作者自述为 v0.3.1 research preview，论文未公开。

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

- prepare_context 压缩历史并保留变化事实的最新值及来源行
- remember_memory/forget_memory 本地任务记忆（SQLite 存储，支持一键清除）
- 提供 Claude Code 插件、Codex 安装包与任意 MCP 客户端的通用部署路径
- 附带离线自检基准与 make reproduce 复现入口

## 适用场景

- 长历史项目对话交接给编码助手时压缩输入并保留最新决策
- 在 Codex 与 Claude Code 之间切换时延续已保存的项目笔记
- 离线复现压缩效果的基准测试

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-21"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-22 264 → 2026-12-21 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2cb2b1c776fe` · [字段定义](../../DATASET.md)*
