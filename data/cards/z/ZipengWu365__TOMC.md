# ZipengWu365/TOMC

⭐ 264 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**面向 MCP 客户端的 CPU 上下文压缩与任务记忆服务**

以 MCP server 形式为 Codex、Claude Code、Cursor、TRAE、WorkBuddy 等客户端提供历史压缩与任务记忆：对用户提交的历史做基于词匹配的压缩，保留最新事实值并附来源行，改动的值标记 STATE? 待核；笔记存于本地 ~/.tomc/memory.sqlite3，可单删或全清。不缩小客户端自身正在进行的会话，短历史收益有限。提供 Claude Code 插件、Codex 安装器、通用 MCP 客户端源码安装与 Python API，附离线自测与基准数字及复现命令。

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

- prepare_context/recall_memory 压缩后保留最新值与来源行，缺失核验标记 STATE?
- 笔记本地存储于 memory.sqlite3，提供 forget_memory 与 tomc erase-all 清除
- 提供 Claude Code 插件市场安装、Codex 安装器与任意 MCP 客户端源码路径
- 提供 make reproduce 离线复现与证据清单，含失败结果

## 适用场景

- 长项目对话中让助手拿到最新决策而不是旧版本
- 在 Codex 与 Claude Code 之间切换时保留已存笔记
- 控制发送给模型的请求输入大小

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L54: ### Any MCP client (Cursor, Claude Desktop, WorkBuddy, TRAE …)

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-30"]
    y-axis "stars" 198 --> 272
    line [265, 266, 264, 204, 264, 264]
```

2026-10-28 265 → 2026-11-30 264（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `388a291680bd` · [字段定义](../../DATASET.md)*
