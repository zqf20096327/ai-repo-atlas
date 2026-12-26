# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 客户端提供 CPU 上下文压缩与任务记忆的服务器**

以 MCP server 形式提供的上下文压缩与任务记忆工具：对手动传入的历史记录按预算压缩，保留事实的最新值并附出处行，改写导致的冲突以 STATE? 标记；笔记存于本地 sqlite，可按笔记本或全部擦除。提供 prepare_context/recall_memory 的 Python API 与 Claude Code/Codex 插件及任意 MCP 客户端的接入路径。限制：不压缩助手当前正在进行的会话，短历史收益有限，基于词匹配而非语义，部分客户端尚未在真机验证。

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

- prepare_context 压缩历史并保留事实最新值与出处行
- 记忆存于本地 ~/.tomc/memory.sqlite3，支持单项与全部擦除
- 提供 Claude Code/Codex 插件与任意 MCP 客户端的通用接入路径
- 离线基准检查可用 make reproduce 复现，附证据与负结果清单

## 适用场景

- 让 AI 编程助手不必每次重新了解项目背景
- 长历史会话中只保留决策的最新版本
- 在多个助手之间迁移并保留已保存的笔记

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
    x-axis ["2026-11-27", "2026-12-05", "2026-12-26"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-27 264 → 2026-12-26 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fc25ba9419ff` · [字段定义](../../DATASET.md)*
