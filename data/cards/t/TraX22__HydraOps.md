# TraX22/HydraOps

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/TraX22/HydraOps) · [官网](https://hydraops.org) · 个人维护

**自托管多智能体桌面/服务器应用：多 agent 协同研究与创作**

开源的多智能体应用：每个 agent 有独立人格、模型、工具与记忆，可并行执行研究、写代码、图像、视频与 3D 任务。以 Windows 桌面安装包或 Linux 无头服务器运行，支持 API 模型或经 OpenAI 兼容服务器接入本地 LLM，并提供 Telegram 与 `/commands` 交互入口。安全机制包括命令逐条审批、`/plan` 只读规划模式、凭证防火墙与工具过滤。架构为 TypeScript pnpm monorepo（Angular + Express + SQLite outbox + NATS JetStream），源码运行需 Node 22+、pnpm 9 与 nats-server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 六个 Markdown 文件定义人格/技能/工具/记忆，可委派任务
- 代码项目使用 Git worktree 隔离，改动经 diff 审批后才合入
- MCP 连接目录（Blender/Unity/ComfyUI/浏览器等）与 Agent Skills 格式技能安装
- 凭证防火墙：密钥加密存储于项目外，本地代理在网络边界注入

## 适用场景

- 在一台自己的机器上运行多个 AI agent 并行处理研究与编码任务
- 让 agent 操作 ComfyUI 工作流生成图像与视频
- 通过 Telegram 随时向 agent 下达任务并审批风险操作

## 场景标签

`多智能体` `编码 Agent` `AI 助手` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: HydraOps is an open-source app where several AI agents work for you in one chat. Each
> L22: Kimi, GLM, MiniMax, OpenRouter, Perplexity, Leonardo) and with local models through any
> L202: Requirements: **Node 22+**, **pnpm 9** and the **nats-server** binary.

## 星数曲线

```mermaid
xychart-beta
    title "TraX22/HydraOps 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-19 10 → 2026-12-25 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `543caabd5e95` · [字段定义](../../DATASET.md)*
