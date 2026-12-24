# ahmedelgabri/ccpeek

⭐ 41 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ahmedelgabri/ccpeek) · 个人维护

**本地索引检索多个编程 Agent 的会话历史**

用 Go 编写的本地工具，把 Claude Code、Pi、Codex CLI、OpenCode、Antigravity 五个编程 Agent 的历史记录统一索引到一个本地 SQLite 归档，提供 Web 仪表盘与终端两种界面。可搜索消息、命令、文件路径与产物，按会话回放提示词与工具调用并查看文件 diff，统计各 Agent/模型/项目的 token 与成本。历史数据保留在本机，明文存储可能含密钥，提供 scan 命令检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将五个编程 Agent 的历史统一索引为本地 SQLite 归档
- Web 仪表盘与 TUI 终端界面，支持 JSON 查询输出
- 按会话回放提示词与工具调用、检查文件 diff
- 按 Agent/模型/项目/日期对比 token 与成本

## 适用场景

- 跨多个编程 Agent 搜索历史会话与命令
- 回放某次会话中的提示词和工具调用排查问题
- 统计对比各模型和项目的 token 用量与成本

## 场景标签

 · 领域:开发者工具/AI 生态

## 证据(README 行号)

> L3: Search conversations, commands and file edits across coding agents. CCPeek indexes your history in one local SQLite 
> L5: Works with **Claude Code, Pi, Codex CLI, OpenCode and Antigravity**.

## 星数曲线

```mermaid
xychart-beta
    title "ahmedelgabri/ccpeek 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 32 --> 42
    line [33, 40, 41, 41]
```

2026-11-25 33 → 2026-12-24 41（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c0d87b6a7235` · [字段定义](../../DATASET.md)*
