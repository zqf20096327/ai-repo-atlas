# raia-live/amfs

⭐ 94 · Python · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/raia-live/amfs) · [官网](https://www.sense-lab.ai) · 组织维护

**给 AI agent 提供跨运行自我改进的记忆与经验引擎**

原名 AMFS 的 Agent Memory File System，现称 SenseLab：为 AI agent 记录每次运行的决策轨迹，按结果对所依赖的知识做置信度升降与衰减，下次运行返回 briefing 与行动建议（act/explore/escalate）。提供文件系统/Postgres/S3 存储适配器、40 工具的 MCP 服务器、REST API、CLI 与 Python/TypeScript SDK，并带 CrewAI、LangGraph、LangChain、AutoGen 等框架集成。本地模式零配置，团队模式可用自托管服务器（Postgres+pgvector）；Apache 2.0，TypeScript SDK 为 BUSL 1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 决策轨迹按结果更新置信度，区分 untested/validated/contested/discredited 状态
- 自动生成对比教训（X 失败、Y 有效）与 regime shift 检测
- 支持文件系统、Postgres+pgvector、S3 三种存储后端，改环境变量即可切换
- MCP 服务器 40 个工具、HTTP REST API、CLI 与双语言 SDK

## 适用场景

- 让部署类 agent 不再重复上周失败过的操作
- 多 agent 团队共享同一份经验知识库
- 为后续微调导出带结果的监督样本轨迹

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The recursive self-improvement engine for AI agents
> L32: This repo is that engine, open source. It runs on a laptop with zero setup, or on your own Postgres for a team of a
> L143: |`amfs-mcp-server`|MCP server for coding agents and desktop clients. stdio by default, `--transport http` too.|

## 星数曲线

```mermaid
xychart-beta
    title "raia-live/amfs 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-22", "2026-11-26", "2026-11-28"]
    y-axis "stars" 87 --> 95
    line [88, 89, 90, 88, 91, 92, 93, 94, 94]
```

2026-10-26 88 → 2026-11-28 94（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f655b0c96d57` · [字段定义](../../DATASET.md)*
