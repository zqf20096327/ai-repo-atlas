# dimensionalOS/dimos

⭐ 4,881 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/dimensionalOS/dimos) · [官网](https://dimensional.org) · 组织维护

**机器人 agentic 操作系统：用自然语言控制多种硬件平台**

开源机器人运行时、SDK 与操作系统，提供导航、操作、感知、空间记忆与 agentic 控制等原语，支持人形、四足、机械臂、无人机等硬件平台（标注 stable/beta/alpha/experimental 成熟度）。Agent 可通过工具调用原语，并结合 VLA/LLM 模型执行策略；提供 dimos CLI 管理 blueprint 生命周期、MCP 服务接入编码 agent，dimTELE 通过托管 broker 实现 WebRTC 浏览器/头显遥操作。需 Ubuntu/macOS/Nix，含仿真回放模式，Python 为主并通过 LCM 支持多语言。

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

- 统一 runtime/SDK 支持四足、人形、机械臂、无人机等平台
- MCP server 与编码 agent（Claude Code/Codex/Cursor）对接
- Ollama 本地 LLM 驱动的 agentic 运行文件
- MuJoCo 仿真与录像回放模式，无需真实硬件即可运行

## 适用场景

- 让 LLM agent 控制四足机器人导航与建图
- 用 Quest 头显或浏览器远程遥操作机器人并采集示教数据
- 在 MuJoCo 仿真中验证机器人蓝图后再部署真机

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L33: Dimensional is the open-source operating system for general robotics. We are a runtime, SDK, and operating system t
> L181: The `dimos` CLI manages the full lifecycle — run blueprints, inspect state, interact with agents, and call skills 
> L192: > Connect a coding agent (Claude Code, Codex, Cursor, …): dimos/agents/mcp/README.md

## 星数曲线

```mermaid
xychart-beta
    title "dimensionalOS/dimos 星数(近 11 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 4809 --> 4887
    line [4815, 4826, 4838, 4845, 4854, 4858, 4864, 4872, 4877, 4878, 4881]
```

2026-12-12 4,815 → 2026-12-22 4,881（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bcfc4cc20bd7` · [字段定义](../../DATASET.md)*
