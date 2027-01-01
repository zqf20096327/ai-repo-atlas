# Reider85/OryaAgent

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Reider85/OryaAgent) · [官网](https://reider85.github.io/OryaAgent/) · 组织维护

**自托管 Python 编码 agent：带长期记忆与 Web UI**

基于 FastAPI、LangGraph 与 Chainlit 的自托管 AI 编码 agent，提供 agent 循环、SSE 流式输出、破坏性操作的权限确认门，以及由六个 Markdown 文件构成的长期记忆（支持混合检索与后台压缩）。通过 YAML 接入 30+ LLM 提供商，带按用户日预算的成本控制与分级路由。依赖 PostgreSQL 与 Redis，提供启动脚本与 Docker 镜像，Web UI 运行于 8001 端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LangGraph 状态机 agent 循环，破坏性操作前有权限确认门
- 六文件长期记忆：原子写入、后台压缩、词法+语义混合检索
- 单一 YAML 接入 30+ LLM 提供商，支持从 aider/continue/cline/opencode 一键导入配置
- 按用户日预算的成本控制与自动模型降级（70/90/100%）

## 适用场景

- 在本地自托管一个带会话记忆的编码助手
- 控制团队使用 LLM API 的每日花费与模型分级
- 通过 Web UI 的 /review、/plan 等命令辅助代码工作

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted AI coding agent with long-term memory, a web UI and 30+ LLM providers.**
> L21: - 🤖 **A real agent loop** — LangGraph state machine with streaming SSE output, automatic failure recovery and an in
> L24: - 🖥️ **Web UI out of the box** — Chainlit chat with session management, provider/model pickers, approve/deny dialog

## 星数曲线

```mermaid
xychart-beta
    title "Reider85/OryaAgent 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 22
    line [13, 19, 21, 21]
```

2026-12-23 13 → 2027-01-01 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2aa4f03a21ef` · [字段定义](../../DATASET.md)*
