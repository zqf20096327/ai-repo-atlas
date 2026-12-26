# avatsaev/pi-studio

⭐ 21 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/avatsaev/pi-studio) · [官网](molagent.ai) · 个人维护

**在任意机器后台运行 Pi 编码 agent 并随处接入的客户端**

Pi Studio 是 Pi 终端编码 agent 的客户端/管理工具，采用 tmux 式架构：无头 daemon 承载 agent、会话、终端与 git worktree，桌面应用、浏览器客户端与 CLI 作为可分离的客户端随时 attach/detach，退出应用后 agent 继续运行。支持通过 SSH 或端到端加密 relay 连接远程机器上的 daemon；可配置 llama.cpp、LM Studio、vLLM 等 OpenAI 兼容本地模型以保留代码与提示词在本机。提供 npm 包、单二进制与 macOS/Windows/Linux 安装包，Scientist 模式附带计算化学技能包 MolAgent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tmux 式 daemon/client 分离架构，退出应用后 agent 持续运行
- 通过 SSH 或 E2EE relay 从任意机器 attach 同一 daemon
- 支持 llama.cpp、LM Studio、vLLM 等 OpenAI 兼容本地模型
- Scientist 模式内置 MolAgent：32 个计算化学/材料技能与 3D 结构查看器

## 适用场景

- 在常开的工作站或服务器上跑编码 agent，笔记本合盖后任务继续
- 通过 SSH 管理远程/集群上的 agent 并随处查看进度
- 用本地模型保证代码与提示词不出本机
- 在 SLURM 集群上让 agent 提交并跟踪分子动力学/量子化学作业

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Pi Studio drives **Pi** — the terminal coding agent by Earendil — **locally or
> L11: remotely**. It works like tmux: a headless daemon runs the agents, and the apps are clients that attach

## 星数曲线

```mermaid
xychart-beta
    title "avatsaev/pi-studio 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 15 --> 22
    line [18, 17, 16, 18, 19, 21, 21]
```

2026-12-17 18 → 2026-12-26 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `32d586ba4c34` · [字段定义](../../DATASET.md)*
