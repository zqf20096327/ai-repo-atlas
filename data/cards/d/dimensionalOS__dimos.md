# dimensionalOS/dimos

⭐ 4,826 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/dimensionalOS/dimos) · [官网](https://dimensional.org) · 组织维护

**机器人通用运行时/SDK：自然语言控制多类硬件**

面向通用机器人的开源运行时、SDK 与操作系统：原生支持导航、操作、感知、空间记忆与 agentic 控制等机器人原语，覆盖人形、四足、机械臂、无人机等硬件平台。agent 可通过工具调用原语执行经典任务，同时调用 VLA/LLM 等模型运行学习策略；提供 MuJoCo 仿真、录制回放、MCP 接入、浏览器远程遥操作（dimTELE）与数据管理工具。以 Python 库与 CLI 形式提供，安装器支持 Ubuntu/NixOS/macOS。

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

- 跨硬件平台（四足/人形/机械臂/无人机）的导航、操作、感知、空间记忆原语
- CLI 管理完整生命周期：运行蓝图、状态检查、日志、MCP 技能调用
- MuJoCo 仿真与无需硬件的录制回放快速上手路径
- dimTELE 浏览器/Quest 头显 WebRTC 远程遥操作，无需开放入站端口

## 适用场景

- 在仿真中先跑通四足/人形机器人导航与 agentic 控制，再迁移到真机
- 用自然语言 agent 通过 MCP 控制机器人执行任务
- 通过浏览器远程遥操作实验室或家中的机器人
- 采集机器人操作数据用于训练策略

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L33: Dimensional is the open-source operating system for general robotics. We are a runtime, SDK, and operating system t
> L178: The `dimos` CLI manages the full lifecycle — run blueprints, inspect state, interact with agents, and call skills 

## 星数曲线

```mermaid
xychart-beta
    title "dimensionalOS/dimos 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 4814 --> 4827
    line [4815, 4826]
```

2026-12-12 4,815 → 2026-12-13 4,826（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `e236cc38cdb4` · [字段定义](../../DATASET.md)*
