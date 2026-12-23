# rokbenko/roboglot

⭐ 304 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rokbenko/roboglot) · [官网](https://pypi.org/project/roboglot/) · 个人维护

**用自然语言指挥机器人、让多机器人协作的通信层**

面向机器人爱好者与开发者的开源工具：将用户自然语言目标交给 LLM，由其逐次调用机器人自身技能（verbs）完成任务；支持单机器人、多机器人组队分工（Team mode）与机器人间护照互验机制。通过适配器接入 Microduck、SO-101 臂、ROS 底盘等 8 种机体，MCP 协议可从 Claude 聊天驱动。限制：仅 SO-101 臂在真实硬件上运行，其余 7 个适配器仅在 mock 上验证，团队跨机协作尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 逐调用机器人 verbs 的 goal-driven 控制循环，含合同/门控约束
- 8 个机器人适配器，每个带 mock 内存替身可无硬件试用
- 多机器人组队分工与 Robot Passport 互信机制
- 通过 Ollama/vLLM/llama.cpp/LM Studio 运行本地 LLM，无需 API key

## 适用场景

- 用一句话指挥 SO-101 机械臂完成挥手等动作
- 给多个机器人下达同一目标让它们自动分工
- 没有机器人时用 mock 体验完整 agent 循环
- 通过 Claude 聊天界面以 MCP 方式操控机器人

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L4:  Roboglot is the communication layer between people and robots, and between robots themselves.
> L6:  Say what you want in your own words, from a terminal or Claude, and an LLM flies the robot, one skill at a time, in
> L56: - **Talk to one robot.** Give it a goal like *"find the ball and kick it"*. An LLM picks one of the robot's own ski

## 星数曲线

```mermaid
xychart-beta
    title "rokbenko/roboglot 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 300 --> 307
    line [301, 302, 305, 306, 305, 304, 304]
```

2026-12-04 301 → 2026-12-23 304（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `81142220ef9a` · [字段定义](../../DATASET.md)*
