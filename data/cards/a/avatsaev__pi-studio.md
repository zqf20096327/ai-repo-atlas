# avatsaev/pi-studio

⭐ 21 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/avatsaev/pi-studio) · [官网](molagent.ai) · 个人维护

**后台运行 Pi 编码 agent 的桌面/CLI 客户端，可随处附加会话**

以 tmux 类似架构运行 Pi 终端编码 agent：无头守护进程承载 agent、会话、终端与 git worktree，桌面应用（macOS/Windows/Linux）与 CLI 作为客户端可随时附加或分离，退出应用后 agent 继续运行，重连恢复完整历史。守护进程可经 SSH 安装到远程工作站或集群，Scientist 模式提供 MolAgent 计算化学技能包（32 个技能、LAMMPS/Gaussian、SLURM 提交、3D 结构查看、Matplotlib 绘图）。支持本地 OpenAI 兼容模型以保持代码与提示不出本机。安装包未经真实身份签名，首次打开会有系统警告。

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

- 守护进程与客户端分离：退出应用后 agent 持续运行，重连取回全部历史
- 桌面应用与 CLI 共享同一守护进程，可经 SSH 附加远程主机
- 自定义 OpenAI 兼容 provider 支持本地模型（llama.cpp/LM Studio/vLLM）
- Scientist 模式（MolAgent）：32 个计算化学技能、SLURM 集群作业与 3D 结构查看

## 适用场景

- 在远程服务器/GPU 主机上后台运行编码 agent，随时从本机附加查看
- 用本地模型运行编码 agent，代码与提示不出本机
- 在 HPC 集群上通过 SSH 让 agent 提交并跟进 SLURM 计算化学作业
- 多窗口同时跟踪同一 agent 会话

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L10: Pi Studio drives **Pi** — the terminal coding agent by Earendil — **locally or
> L11: remotely**. It works like tmux: a headless daemon runs the agents, and the apps are clients that attach
> L26: - **Attach from anywhere.** Pi Studio Desktop and the CLI attach to the same daemon, directly or over SSH.

## 星数曲线

```mermaid
xychart-beta
    title "avatsaev/pi-studio 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 15 --> 22
    line [18, 17, 16, 18, 19, 21, 21]
```

2026-12-17 18 → 2026-12-28 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3baf52d3c6ee` · [字段定义](../../DATASET.md)*
