# dimensionalOS/dimos

⭐ 4,914 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/dimensionalOS/dimos) · [官网](https://dimensional.org) · 组织维护

**机器人的 agentic 操作系统：用自然语言与多智能体控制实体硬件**

Dimensional 提供面向通用机器人的运行时、SDK 与 CLI，将导航、操作、感知、空间记忆等机器人原语封装为可供 agent 工具调用的接口，支持四足、人形、机械臂、无人机等硬件平台，并提供 MuJoCo 仿真、录制回放、MCP server 接入编码 agent、WebRTC 远程遥操作（dimTELE）与数据管理工具。安装提供官方脚本、手动安装与源码 checkout；PyPI 上的旧打包版本已停止更新。文档标注了各硬件的 stable/beta/alpha/experimental 支持等级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人原语（导航/操作/感知/空间记忆）可被 agent 工具调用
- 支持 Unitree Go2/G1、xArm、DJI 无人机等多平台，按 stable/alpha/experimental 分级
- MCP server 可接入 Claude Code、Codex、Cursor 等编码 agent
- dimTELE 浏览器/Quest 头显 WebRTC 远程遥操作

## 适用场景

- 让 LLM agent 通过工具调用控制四足机器人导航与操作
- 在 MuJoCo 仿真或录制回放中无硬件开发机器人系统
- 通过浏览器或 Quest 头显远程遥操作机器人并采集示教数据

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L33: Dimensional is the open-source operating system for general robotics. We are a runtime, SDK, and operating system t
> L182: The `dimos` CLI manages the full lifecycle — run blueprints, inspect state, interact with agents, and call skills 

## 星数曲线

```mermaid
xychart-beta
    title "dimensionalOS/dimos 星数(近 20 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4805 --> 4926
    line [4815, 4826, 4838, 4845, 4854, 4858, 4864, 4872, 4877, 4878, 4881, 4887, 4891, 4893, 4897, 4900, 4908, 4913, 4916, 4916]
```

2026-12-12 4,815 → 2027-01-02 4,916（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3c577107b0f0` · [字段定义](../../DATASET.md)*
