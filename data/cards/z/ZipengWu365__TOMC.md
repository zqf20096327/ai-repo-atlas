# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 编码助手提供上下文压缩与任务记忆的服务端**

TOMC Memory 是一个 MCP 服务器，压缩用户交给它的历史对话并维护任务记忆，输出最新有效值及其出处，支持通过 remember_memory/forget_memory 在本地 SQLite 存取笔记。面向使用 Codex、Claude Code、Cursor 等 MCP 客户端的开发者。限制：不干预客户端自身管理的会话，短历史收益有限，匹配基于字面而非语义，部分客户端（Cursor/TRAE/WorkBuddy）安装路径未经实机验证。提供 Python API、桌面伴侣（beta）与离线复现脚本。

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

- 基于 MCP 协议，支持 Claude Code 插件、Codex 安装器与任意 MCP 客户端源码接入
- 本地记忆存储于 ~/.tomc/memory.sqlite3，支持单条与全部擦除
- 提供离线回归检查（make reproduce）与证据台账，数字含样本量与负面结果
- 默认预算策略：10K token 保留 80%，1M 保留 60%，不低于 1,024 token

## 适用场景

- 让助手在新会话中直接取回项目决策的最新版本而无需重新说明
- 长历史对话发送前压缩输入以减少 token 占用
- 在 Codex 与 Claude Code 之间迁移并保留已保存的笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L54: ### Any MCP client (Cursor, Claude Desktop, WorkBuddy, TRAE …)

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-14", "2026-12-05", "2026-12-13"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-14 264 → 2026-12-13 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9eae294183ad` · [字段定义](../../DATASET.md)*
