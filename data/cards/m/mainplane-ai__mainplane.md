# mainplane-ai/mainplane

⭐ 1,078 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mainplane-ai/mainplane) · [官网](https://mainplane.ai) · 组织维护

**开源自托管 agent 编排框架：在自有机器上运行和管理多 agent**

Mainplane 是一个开源的 agent harness 与多机工作区：用户以自有订阅（Claude Code、Codex、OpenCode Go）或 API key 接入模型，在自有机器上运行 agent。架构由一个 server（控制面，保存状态与密钥）和多个 worker（执行终端命令）组成，内置 WireGuard 私有网络免 Tailscale，支持跨机器共享文件与内存、项目看板、编排 subagent、手机端访问与终端 UI。MIT 许可，自托管，单机即可运行。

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

- server/worker 多机架构，一台常开机作为控制面，多机作为 worker
- 内置 WireGuard 私有网络，无需 Tailscale
- 支持终端、浏览器 Web UI、手机端访问，数据全量同步
- 编排 bot 将项目拆分并调度 subagent 完成

## 适用场景

- 把整个项目交给一个 bot 拆分并交给多个 subagent 执行
- 在手机上远程查看和控制家中/服务器上的 agent 会话
- 多台 Mac/Windows/Linux 机器共享文件与 agent 记忆

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Mainplane is an open source agent harness and multi-machine workspace. Bring your own Claude, Codex, or OpenCode Go
> L86: Claude Code and Codex are coding agents in one terminal on one machine. Mainplane is a harness for many agents acro
> L98: Yes. Mainplane is open source under the MIT license, and you host it yourself. You pay only for your model subscrip

## 星数曲线

```mermaid
xychart-beta
    title "mainplane-ai/mainplane 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1038 --> 1082
    line [1041, 1042, 1043, 1046, 1051, 1053, 1055, 1058, 1059, 1063, 1070, 1077, 1079, 1078, 1078]
```

2026-12-10 1,041 → 2026-12-29 1,078（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `48a702b62830` · [字段定义](../../DATASET.md)*
