# Kevin-Liu-01/Agent-Machines

⭐ 29 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Kevin-Liu-01/Agent-Machines) · [官网](https://agent-machines.dev) · 个人维护

**给 agent 搭建云端运行机的控制平面与配置工具**

提供在 Daytona/E2B/Sprites/Vercel Sandbox 云沙箱上安装并运行 Claude Code、Codex、Hermes 或 OpenClaw 的构建组件：运行时适配器、计算适配器、引导配置、浏览器终端控制台、生命周期内核与多 agent 仪表盘，内置 126 个技能与 39 个 MCP 服务器的目录。包暴露三层接口（mux、control-plane、hosted client），MIT 许可，托管部署需配置 Clerk 与 Supabase。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类计算适配器：Daytona、E2B、Sprites、Vercel Sandbox 的供给/执行/巡检/销毁
- 四类运行时适配器：Claude Code、Codex、Hermes、OpenClaw 经共享边界安装运行
- 内置 126 个技能与 39 个 MCP 服务器的目录，分发现/安装/验证三步
- 三层公开接口：createMux、AgentMachinesControlPlane、hosted SDK，另有 CLI

## 适用场景

- 在云端沙箱启动并从浏览器操作 agent CLI
- 用仪表盘统一管理多个 agent 工作区的文件、日志与定时任务
- 在自己的代码中直接调用 mux 或生命周期内核管理沙箱

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent Machines runs **Claude Code, Codex, Hermes or OpenClaw** on a cloud
> L26: |Compute adapters|Provision, execute, inspect, and tear down machines on Daytona, E2B, Sprites, or Vercel Sandbox|P
> L74: |Lifecycle kernel|`AgentMachinesControlPlane` from `agent-machines/control-plane`|You need desired state, durable o

## 星数曲线

```mermaid
xychart-beta
    title "Kevin-Liu-01/Agent-Machines 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-16", "2026-12-25"]
    y-axis "stars" 28 --> 31
    line [29, 30, 29, 29]
```

2026-11-26 29 → 2026-12-25 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e254421d7dc3` · [字段定义](../../DATASET.md)*
