# A79-ai/ampup-memory

⭐ 70 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/A79-ai/ampup-memory) · [官网](https://www.ampup.ai/) · 组织维护

**给编码 agent 用的记忆服务：从成功运行中学习经验**

以 Rust 编写的 agent 记忆服务：在任务开始时向 agent 提供 get_advice，从过往成功运行中学习经验笔记；笔记、文档与对话被转为可检索的段落与事实，每条事实引用来源并执行来源级读权限。存储为 Apache Iceberg 表，可本地 `serve --local` 或在自管的 catalog 与 bucket 上运行。提供 MCP server、Claude Code 插件、Web UI（Studio）与 Python/TypeScript 客户端；无模型配置时仍可存储与关键词检索，但不提供 advice。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从成功运行中学习 advice，任务开始时经 MCP 提供 get_advice
- 每条事实引用来源并执行来源级读权限
- 存储为 Apache Iceberg 表，支持本地或自托管 catalog/bucket
- 提供 MCP server、Claude Code 插件与 Studio Web UI

## 适用场景

- 让编码 agent 复用过往会话中总结的经验，避免重复走错路
- 为团队沉淀带有来源与权限控制的事实与流程笔记
- 在本地以 Iceberg 表格式保有 agent 会话与轨迹数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L49:     task([Agent starts a task]) -->|get_advice| advice[Advice for this kind of task]
> L156: index step for you. The plugin starts the local server itself when nothing is running on port 8080
> L157: (`AMPUP_MEMORY_AUTOSTART=0` turns that off). Other agents: coding agents.

## 星数曲线

```mermaid
xychart-beta
    title "A79-ai/ampup-memory 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 76
    line [4, 8, 13, 28, 30, 38, 44, 48, 52, 53, 61, 67, 69, 70, 70]
```

2026-11-26 4 → 2026-12-24 70（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9413e8524d77` · [字段定义](../../DATASET.md)*
