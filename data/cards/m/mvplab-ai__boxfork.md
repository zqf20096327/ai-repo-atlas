# mvplab-ai/boxfork

⭐ 20 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/mvplab-ai/boxfork) · [官网](https://boxfork.dev) · 组织维护

**自托管的 agent 代码沙箱服务：可快照/分叉的 CPU/GPU 隔离环境**

以单个二进制把 Linux 机器变成 agent 沙箱服务：为 agent 生成的代码提供 gVisor 隔离的 Linux 沙箱，支持按沙箱分配整个 NVIDIA GPU、环境快照与多副本分叉（如并行尝试多个方案、RL 多 episode 从同一快照启动）。接入方式包括 Python/TypeScript SDK、CLI、HTTP API 与 MCP server，守护进程自身不调用模型。提供 AWS/GCP/k3s 部署指南，Apache-2.0 许可，无账号与遥测；目前仅在部分机型与单 GPU 场景验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单命令安装（含 gVisor），无需 Kubernetes/数据库/账号
- gpu=1 为每个沙箱分配独占 NVIDIA GPU，空闲可释放
- 快照与 fork：同一状态并行派生多个沙箱
- 通过 MCP、JSON Schema 工具集、SDK/HTTP API 接入任意 agent

## 适用场景

- 让 AI agent 在本地隔离环境中安全执行其生成的代码
- 需要 GPU 跑模型/微调/训练的 agent，但代码数据须留在自己网络内
- 强化学习或评测中从同一快照批量启动相同环境

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: **The open-source AI sandbox for agents: CPU and GPU sandboxes that you can snapshot and fork, on your own machine.*
> L72: - **Any model and any agent.** Agent apps connect through MCP.
> L76:  The daemon itself never calls a model.

## 星数曲线

```mermaid
xychart-beta
    title "mvplab-ai/boxfork 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3 --> 21
    line [4, 7, 8, 9, 10, 13, 15, 16, 20]
```

2026-12-07 4 → 2026-12-28 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `885269bb1755` · [字段定义](../../DATASET.md)*
