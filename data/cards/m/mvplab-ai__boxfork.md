# mvplab-ai/boxfork

⭐ 20 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/mvplab-ai/boxfork) · [官网](https://boxfork.dev) · 组织维护

**自托管的 AI agent 代码沙箱：可快照、可 fork 的 CPU/GPU 隔离执行环境**

面向 AI agent 的沙箱运行时：在一台自有 Linux 机器上运行 daemon，通过 gVisor 为每个沙箱提供用户态内核隔离，支持把沙箱快照并 fork 成多份（约 490 ms）或重置到快照（64 ms 起），单沙箱可独占一块 NVIDIA GPU。通过 CLI、Python/TypeScript SDK、HTTP API 和 MCP server 交付，可接入 Claude Code、Cursor 等 MCP 客户端；提供 Helm chart 与 Kubernetes operator 扩展到多机。Apache-2.0 许可，无许可证密钥与遥测。macOS 只能作为客户端，daemon 需要 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 沙箱可 fork 与快照重置，适配强化学习的 episode 间重置
- 每个沙箱运行在 gVisor 用户态内核下，支持 `--isolation` 多级隔离策略
- 提供 Python/TypeScript SDK、CLI、HTTP API 与 MCP server 四类客户端
- 提供 Helm chart 与 Kubernetes operator 用于多节点部署

## 适用场景

- 给 coding agent 一个隔离环境来安装依赖、跑测试、改代码
- 为并行实验 fork 出多份相同环境的沙箱副本
- 强化学习训练中在两个 episode 之间重置环境快照
- 让代码和数据留在自己机器上而非托管沙箱服务

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: The open-source sandbox for AI agents.
> L71: AI agents install packages, run tests, change files and train models.
> L117: The daemon itself never calls a model.

## 星数曲线

```mermaid
xychart-beta
    title "mvplab-ai/boxfork 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 3 --> 21
    line [4, 7, 8, 9, 10, 13, 15, 16, 20, 20]
```

2026-12-07 4 → 2027-01-02 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d90303a78aed` · [字段定义](../../DATASET.md)*
