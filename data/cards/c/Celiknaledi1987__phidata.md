# Celiknaledi1987/phidata

⭐ 673 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Celiknaledi1987/phidata) · [官网](https://celiknaledi1987.github.io/phidata/) · 个人维护

**Windows 10/11 上构建带记忆与知识的 AI Agent 的 Python 框架参考页**

Phidata 是用于构建 AI agent 的 Python 框架，支持通过 `Agent` 类配置模型、系统提示与工具列表，开启 `memory=True` 可跨会话保留对话上下文；支持 agent 团队（team）编排，可用 `SqliteStorage` 持久化存储使历史在重启后保留。框架从工具函数的 docstring 生成工具 schema。本仓库以参考页/访谈形式呈现一名后端开发者在 Windows 11 本地运行 Phidata 的工作流，并链接 GitHub Pages 参考文档与安装指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 类支持模型、系统提示与 tools 列表配置，memory=True 跨会话保留上下文
- agent 团队（team）编排，SqliteStorage 持久化会话历史
- 从工具函数 docstring 自动构建工具 schema
- 面向 Windows 10/11 本地运行，附安装指南与在线参考页

## 适用场景

- 在 Windows 工作站本地调试 agent 与工具调用
- 为内部支持类机器人搭建带记忆的多 agent 系统
- 用 SQLite 存储跨重启保留 agent 会话历史

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Phidata - AI Agent Framework on Windows 10/11
> L25: Most mornings I poke at one agent in a plain Python file, swap a tool in, see what breaks. Phidata's `Agent` class 
> L39: I switch the storage from the default to a SQLite `storage=SqliteStorage(...)` on the agent or the team, run the sa

## 星数曲线

```mermaid
xychart-beta
    title "Celiknaledi1987/phidata 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 637
    line [57, 183, 267, 374, 437, 504, 571, 585, 585]
```

2026-12-24 57 → 2027-01-02 585（+528）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f6d5f78d49a9` · [字段定义](../../DATASET.md)*
