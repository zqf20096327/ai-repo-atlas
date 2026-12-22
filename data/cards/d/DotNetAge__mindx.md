# DotNetAge/mindx

⭐ 36 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/DotNetAge/mindx) · [官网](https://mindx.chat) · 组织维护 · 中文 README

**给开发者与企业提供常驻多智能体编排运行时**

以单个 Go 可执行文件分发的常驻 Agent Harness：内置调度内核、分级记忆、智能体日历、GoChat 模型网关与 WebSocket JSON-RPC 接入网关。用户下达目标与验收标准后，系统拆解任务、以 Agent/Skill/Team 三层结构装配执行、复盘沉淀技能供复用。通过 Docker/Homebrew/Snap/Flatpak/APT/二进制等渠道分发，支持离线私有化部署；核心另拆为 gochat/goagent/goharness 三个 Go 库。Windows 无原生内核，经桌面端走 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制常驻运行，带 CLI、TUI 与 JSON-RPC 网关
- Agent/Skill/Team 三层结构支持独立安装、替换与共享
- 任务复盘将经验沉淀为可复用技能
- gochat/goagent/goharness 三个核心可作独立 Go 库引入

## 适用场景

- 企业内网或离线环境的私有化智能体部署
- 长期自动化值守的定时与周期任务
- 多智能体协同推进长周期项目
- 通过智能体日历无人值守推进任务并定期汇报

## 场景标签

`Agent 框架` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: **让一支有职能、有记忆、会进化的智能体团队，在你的机器上长期在岗。**
> L13: MindX 不是聊天工具，也不是只跑一次调用的 Agent 框架。它把调度、记忆、技能、工具、协作和值守做成一个常驻的 Harness：你给目标和验收标准，它组队、拆解、执行、汇报，并把这一轮的经验沉淀成下一次能直接用的技能。内核
> L106: - **Agent Harness 调度内核**：负责任务拆解、自省推理、子代理委派、团队编排与持久化任务管理，是 MindX 常驻运行的核心。

## 星数曲线

```mermaid
xychart-beta
    title "DotNetAge/mindx 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-21 36 → 2026-12-22 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0edd94e1407b` · [字段定义](../../DATASET.md)*
