# rokbenko/roboglot

⭐ 305 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/rokbenko/roboglot) · [官网](https://pypi.org/project/roboglot/) · 个人维护

**用自然语言控制机器人并让多机器人协作的通信层**

以 LLM 为机器人'大脑'的通信层：用户用自然语言下达目标，LLM 逐次调用机器人自身声明的动词技能并受合同约束（允许的技能、步数上限、人工确认与中止条件）。支持单机器人与多机器人 Team 模式分工协作，机器人间通过签名的 Robot Passport 相互核验后通信。可通过终端、网页或 Claude（MCP）下发目标。当前 10 个机器人适配器中仅 SO-101 臂在真实硬件运行，其余在 mock 上运行。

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

- LLM 逐动词驱动机器人的 goal-directed 控制循环
- 多机器人 Team 模式：各自带 LLM 并自行分工
- Robot Passport 机制：未见过面的机器人先互验签名再通信
- MCP 集成，可从 Claude 对话中控制机器人

## 适用场景

- 用一句话指挥 SO-101 机械臂完成动作
- 给一组机器人下达同一目标并观察其分工
- 通过 Claude 聊天界面以 MCP 方式操控机器人
- 无机器人时用 mock 后端体验 agent 循环

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L4:  Roboglot is the communication layer between people and robots, and between robots themselves.
> L53: - **Talk to one robot.** Give it a goal like *"find the ball and kick it"*. An LLM picks one of the robot's own ski
> L57: - **Bring any LLM.** Claude, OpenAI, Gemini, Grok, Mistral, DeepSeek, Cohere, Qwen, Kimi, GLM and Meta work over th

## 星数曲线

```mermaid
xychart-beta
    title "rokbenko/roboglot 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 300 --> 307
    line [301, 302, 305, 306, 305]
```

2026-12-04 301 → 2026-12-16 305（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `57aed62e6958` · [字段定义](../../DATASET.md)*
