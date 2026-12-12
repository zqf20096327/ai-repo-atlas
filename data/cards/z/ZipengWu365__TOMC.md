# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 Codex、Claude Code 等 MCP 客户端提供上下文压缩与任务记忆**

以 MCP server 与 Python 库形式提供的上下文压缩与任务记忆工具：对用户交给它的历史与笔记做任务导向压缩（默认预算保留 80% 至 60% 的历史），返回最新事实值并标注可疑的 STATE? 行；笔记存于本地 ~/.tomc/memory.sqlite3，可用 forget_memory 或 tomc erase-all 清除。提供 Claude Code 插件、Codex 安装包、源码安装三条路径，支持 Cursor/TRAE/WorkBuddy 等任意 MCP 客户端配置写入。限制：不压缩客户端自身对话，短历史收益小，匹配词语而非语义；Cursor 等客户端未在真机核验。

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

- 提供 prepare_context/recall_memory/remember_memory 的 Python API，无额外依赖
- Claude Code 插件市场安装与 Codex 安装包两条专用路径
- tomc setup --write 支持写入 Cursor/Claude Desktop/TRAE 等 MCP 客户端配置并自动备份
- 提供 tomc doctor 检查与 make reproduce 离线复现

## 适用场景

- 换新会话或换客户端时不再重复说明项目背景
- 长项目历史超 10K tokens 时压缩发给模型的输入
- 跨 Codex 与 Claude Code 保存并延续任务笔记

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
    x-axis ["2026-11-13", "2026-12-05", "2026-12-12"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-13 264 → 2026-12-12 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0a1f21032509` · [字段定义](../../DATASET.md)*
