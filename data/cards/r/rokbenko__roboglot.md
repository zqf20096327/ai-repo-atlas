# rokbenko/roboglot

⭐ 305 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/rokbenko/roboglot) · [官网](https://pypi.org/project/roboglot/) · 个人维护

**用 LLM 当大脑、以自然语言指挥和互联机器人的通信层**

Roboglot 定位为人与机器人、机器人彼此之间的通信层：用户用自然语言给出目标，LLM 作为'飞行员'逐个调用机器人自身声明的技能（verbs），并受合同约束——允许哪些技能、最多几步、何时需人工确认、何时中止。支持单机器人、多机器人团队分工（Team mode），以及从未相遇的机器人互相校验所有者签名的 Passport 后通信。8 个机器人适配器中仅 SO-101 真机跑通，其余在 mock 上运行；可从终端、网页或 Claude 经 MCP 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 逐个调用机器人 verbs 并受安全合同（allowlist/步数/人工确认/中止）约束
- 多机器人 Team mode：各自带 LLM、互相沟通分工
- Robot Passport：从未相遇的机器人先互验签名再通信
- 每个适配器自带 mock 后端，无机器人也可试用

## 适用场景

- 没有真机时用 mock 后端在 60 秒内体验 agent 循环
- 用一句话驱动 LeRobot SO-101 机械臂执行目标
- 把多个异构机器人接入一处统一指挥并让它们协作

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Roboglot is the communication layer between people and robots, and between robots themselves.
> L56: - **Stay in charge.** A goal can come from a chat, the page, a command line or a `.glot` task file. Whichever way i
> L57: - **Bring any LLM.** Claude, OpenAI, Gemini, Grok, Mistral, DeepSeek, Cohere, Qwen, Kimi, GLM and Meta work over th

## 星数曲线

```mermaid
xychart-beta
    title "rokbenko/roboglot 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 300 --> 307
    line [301, 302, 305, 306, 305, 305]
```

2026-12-04 301 → 2026-12-17 305（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ac425345cd6f` · [字段定义](../../DATASET.md)*
