# dimensionalOS/dimos

⭐ 4,854 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/dimensionalOS/dimos) · [官网](https://dimensional.org) · 组织维护

**机器人 agentic 操作系统：用自然语言控制各类硬件平台**

开源的通用机器人运行时、SDK 与操作系统，原生支持导航、操作、感知、空间记忆等机器人原语，覆盖人形、四足、机械臂、无人机等硬件。agent 可通过工具调用原语处理经典任务，同时结合 VLA/LLM 等模型执行学习策略；模块通过标准化消息通信，Blueprint 以 autoconnect 组合并接线。提供 dimos CLI、MCP 接口、MuJoCo 仿真、录制回放，以及托管式远程遥操作 dimTELE。支持 Ubuntu/NixOS/macOS，Python 为主并经 LCM 支持多语言。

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

- 原生支持导航、操作、感知、空间记忆与 agentic 控制等机器人原语
- 支持人形/四足/机械臂/无人机等多类硬件平台（Unitree、DJI、xArm 等）
- 提供 dimos CLI 管理 blueprint 运行、状态检查、日志与 MCP 技能调用
- 支持 MuJoCo 仿真运行与无需硬件的录制会话回放

## 适用场景

- 在 MuJoCo 仿真中无硬件跑四足导航与人形控制
- 通过浏览器或 Quest 头显远程遥操作机器人
- 把摄像头图像流接入 MCP 后端的 LLM agent 做推理与动作执行
- 用本地 Ollama 模型跑 agentic 四足 blueprint

## 场景标签

 · 领域:机器人/agentic 基础设施

## 证据(README 行号)

> L33: Dimensional is the open-source operating system for general robotics. We are a runtime, SDK, and operating system t
> L176: # Agent CLI and MCP

## 星数曲线

```mermaid
xychart-beta
    title "dimensionalOS/dimos 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4812 --> 4857
    line [4815, 4826, 4838, 4845, 4854]
```

2026-12-12 4,815 → 2026-12-16 4,854（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `03c1f78149a3` · [字段定义](../../DATASET.md)*
