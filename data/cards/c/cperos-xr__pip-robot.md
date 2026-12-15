# cperos-xr/pip-robot

⭐ 3 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/cperos-xr/pip-robot) · [官网](https://cperos-xr.github.io/pip-robot/) · 个人维护

**可自组装的开源 AI 家用机器人：看听说话、记忆并自我改代码**

由廉价开发板（Orange Pi 大脑、ESP32 触屏面部、RP2040 电机板）搭建的模块化开源家用机器人，具备视觉识别、语音对话、长期记忆、双轮行驶与自平衡翘轮等功能。通过 Anthropic API 或 OpenRouter 接入用户自选的大模型，机载 RoboDev 编码代理可按语音指令修改自身软件并在启动失败时回滚；提供 MCP 服务器让外部 agent 操控机器人。需一个 OpenRouter 或 Anthropic API key，非套件，需自行准备零件组装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机载编码代理 RoboDev：语音/文本下指令改代码、提交、重启失败自动回滚
- MCP 服务器使 Claude Code/Claude Desktop 等 agent 可查看并操作机器人
- 大脑可为 Raspberry Pi、Orange Pi、旧笔记本或旧 Android 手机，零件可自由替换
- 安全设计：电机锁定、固件备份、隐私扫描与摄像头物理开关

## 适用场景

- 自己动手组装并定制一台 AI 家用机器人
- 让机器人按自然语言指令为自己开发新应用
- 作为多 agent 接入实体机器人的实验平台

## 场景标签

`编码 Agent` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Pip is a small, modular, AI-powered robot built from cheap hobby boards. It sees, hears, talks, remembers, drives on
> L25: - **Thinks with the model you choose.** Claude through the Anthropic API or any OpenRouter model; switch from the
> L32: - **RoboDev.** A coding agent that lives on the robot. Ask by voice or text for a new app or a fix: it edits the co

## 星数曲线

```mermaid
xychart-beta
    title "cperos-xr/pip-robot 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d36588a52aaf` · [字段定义](../../DATASET.md)*
