# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 客户端提供 CPU 上下文压缩与任务记忆的服务器**

一个 MCP 服务器，对用户交给它的历史记录与笔记做压缩，只保留最新事实值并附来源行，供 Codex、Claude Code、Cursor 等客户端接入；以 `prepare_context`/`recall_memory` 等工具和 Python API 形式提供，笔记存储在本机 SQLite。README 明确限制：不压缩客户端自身会话、短历史节省有限、按词匹配可能漏改写更新，且 Cursor/TRAE/WorkBuddy 的接入未经真机验证，论文尚未公开。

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

- 压缩后仅返回事实最新值并附来源行，变更值标记 STATE? 供人工核查
- 离线自检 144 题、预算内全部命中最新值（作者自述，自认非独立评测）
- 通过 Claude Code 插件、Codex 安装脚本或源码方式接入任意 MCP 客户端
- 笔记本机存储 ~/.tomc/memory.sqlite3，提供 forget_memory 与 erase-all 清除命令

## 适用场景

- 让 AI 编程助手记住项目技术选型的最新决定，避免旧答案回传
- 把超长项目聊天历史压缩后再发给模型以减少输入 token
- 在 Codex 与 Claude Code 之间迁移并延续已保存的任务笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-28"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-29 264 → 2026-12-28 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5954d4d51822` · [字段定义](../../DATASET.md)*
