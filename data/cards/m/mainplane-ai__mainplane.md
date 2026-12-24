# mainplane-ai/mainplane

⭐ 1,063 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mainplane-ai/mainplane) · [官网](https://mainplane.ai) · 组织维护

**自托管的多机 agent 编排工具：用自己的订阅在自有机器上运行 bots**

开源 agent harness 与多机工作区：用户接入自己的 Claude/ChatGPT/OpenCode Go 订阅或 API key，将多台 Mac/Windows/Linux 机器连成 mesh 网络，一台轻量 server 作控制平面并默认兼作 worker，agents 在 worker 上执行终端命令。提供项目视图与主 bot 仪表盘通知、编排者 bot 拆分任务并调度子 agents、手机端完整功能访问、跨机共享内存与文件（Linux 托管远程文件系统）、终端 UI。内置 WireGuard 私有网络，无需 Tailscale。MIT 许可，自托管，一行脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一台 server + 多个 worker 的多机 agent 编排，自带 WireGuard 私有网络
- 编排者 bot 可接管整个项目并调度子 agents
- 手机端以完整功能访问项目、agents 与仪表盘
- 支持 Claude 订阅、ChatGPT 订阅、OpenCode Go、API key 与本地模型

## 适用场景

- 把整个项目交给一个 bot 拆分并协调多个子 agents 完成
- 在手机上查看和继续家里/公司机器上运行的 agent 任务
- 多台机器共享同一份 agent 内存与文件系统

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Mainplane is an open source agent harness and multi-machine workspace. Bring your own Claude, Codex, or OpenCode Go
> L27: 1. Identify the correct roles for the machines you control. One Mainplane server: this runs the mesh network, holds
> L86: Claude Code and Codex are coding agents in one terminal on one machine. Mainplane is a harness for many agents acro

## 星数曲线

```mermaid
xychart-beta
    title "mainplane-ai/mainplane 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1039 --> 1065
    line [1041, 1042, 1043, 1046, 1051, 1053, 1055, 1058, 1059, 1063]
```

2026-12-10 1,041 → 2026-12-24 1,063（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eeffa4c612ae` · [字段定义](../../DATASET.md)*
