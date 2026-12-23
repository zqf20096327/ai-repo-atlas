# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**给 AI 编码助手提供上下文压缩与任务记忆的 MCP 服务器**

以 MCP 服务器形式为 Codex、Claude Code、Cursor、TRAE、WorkBuddy 等客户端提供任务记忆与上下文压缩：从 handed-in 历史与笔记中提取最新事实值（如 framework = Litestar）并附出处行，默认预算保留 80%（10K tokens）至 60%（1M）的历史，改写型更新标记 STATE? 待人工核验。提供 Claude Code 插件、Codex 安装包、源码安装与 Python API，笔记存于本地 sqlite，v0.3.1 为 research preview，论文未公开。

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

- MCP 服务器形式接入 Claude Code/Codex/Cursor 等客户端
- 只返回变更事实的最新值并附来源行，可离线复现检查
- 本地存储 ~/.tomc/memory.sqlite3，支持逐条或全量删除
- 提供 Python API（prepare_context，无依赖）与 tomc doctor 自检

## 适用场景

- 换新会话时不用重复向 AI 助手解释项目背景
- 长项目历史中让助手拿到决策的最新版本而非旧值
- 在 Codex 与 Claude Code 之间迁移并保留已存笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-23"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-24 264 → 2026-12-23 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8a884f3cc922` · [字段定义](../../DATASET.md)*
