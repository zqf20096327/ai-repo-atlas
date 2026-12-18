# rokbenko/roboglot

⭐ 305 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/rokbenko/roboglot) · [官网](https://pypi.org/project/roboglot/) · 个人维护

**用 LLM 作为大脑驱动机器人执行目标的通信层**

作为人与机器人、机器人与机器人之间的通信层：用户用自然语言给出目标，LLM 作为 pilot 逐一调用机器人自身声明的技能（verbs），并受合同约束（允许技能、步数上限、人工确认点）。支持单机与团队模式（每台机器人各配 LLM，互相分工），机器人通过带签名的 passport 相互认证后通信。提供 8 个机器人适配器，其中 SO-101 臂已在真实硬件上运行，其余 7 个仅在 mock 上运行；可从终端或经 MCP 从 Claude 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言目标驱动的单机器人控制（LLM 逐个调用声明的 verbs）
- Team mode：多机器人各自配 LLM 并分工协作
- Robot Passport：未谋面的机器人相互验证签名后通信
- 支持 MCP，可从 Claude 聊天中驱动机器人

## 适用场景

- 用一句话让 SO-101 机械臂执行挥手等动作
- 给一组异构机器人同一个目标并让它们分工
- 从 Claude 对话中通过 MCP 控制机器人

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L4:  Roboglot is the communication layer between people and robots, and between robots themselves.
> L57: - **Bring any LLM.** Claude, OpenAI, Gemini, Grok, Mistral, DeepSeek, Cohere, Qwen, Kimi, GLM and Meta work over th

## 星数曲线

```mermaid
xychart-beta
    title "rokbenko/roboglot 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 300 --> 307
    line [301, 302, 305, 306, 305, 305]
```

2026-12-04 301 → 2026-12-18 305（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c2a6a118071a` · [字段定义](../../DATASET.md)*
