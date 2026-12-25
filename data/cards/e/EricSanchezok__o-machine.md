# EricSanchezok/o-machine

⭐ 34 · Rust · MPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/EricSanchezok/o-machine) · 个人维护 · 中文 README

**个人 AI 代理运行时：可自定技能、工具与设备的助手**

Rust 编写的个人 AI 代理：核心为事件记录内核，调度任务、维护历史并调用语言模型。提供终端 CLI 与 Homie 桌面伴侣接入同一代理，跨设备共享记忆；支持一条消息重定向多个并行任务、通过 MCP 连接工具、教授技能、定时自动化，另有 Embodied 扩展经适配器接入 Minecraft、LIBERO Kitchen 等环境，可用 Python/TypeScript SDK 编写适配器。安装需 Linux/macOS 上的 Docker Compose v2，运行 setup 向导。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 内核以事件溯源记录状态，前台可并行处理多个请求并合并/丢弃待发回复
- MCP 接入工具、可教授技能、配置工作区与定时自动化
- Homie 桌面伴侣 + CLI 多端接入同一代理，偏好跨设备生效
- Embodied 扩展提供 Minecraft 与 LIBERO Kitchen 适配器，SDK 支持自建

## 适用场景

- 在终端/桌面端与个人助手对话并让其后台执行任务
- 通过 MCP 将工作区测试、issue 跟踪等工具接入代理流程
- 让代理以机器人/机械臂形态进入模拟环境行动

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L74: The name comes from Alan Turing’s 1939 *oracle machine*. In O-Machine, a Rust kernel keeps a record of events and c
> L76:  Homie and the CLI connect to the Rust kernel, which schedules work, maintains history and communicates with models

## 星数曲线

```mermaid
xychart-beta
    title "EricSanchezok/o-machine 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 0 --> 37
    line [3, 4, 34]
```

2026-12-19 3 → 2026-12-25 34（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `676501d011a7` · [字段定义](../../DATASET.md)*
