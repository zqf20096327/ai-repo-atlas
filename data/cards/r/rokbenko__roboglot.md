# rokbenko/roboglot

⭐ 305 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/rokbenko/roboglot) · [官网](https://www.quackd.org) · 个人维护

**用自然语言经 LLM 驱动机器人并让多机器人协作的通信层**

Roboglot 是位于人与机器人、机器人与机器人之间的通信层：用户以自然语言下达目标，LLM 作为'驾驶员'逐步调用机器人自身的技能动词，直至完成或判定不可行。支持单机器人控制与团队协作模式（各配一个 LLM 并自行分工），机器人可携带所有者签名的 Passport 相互验证后通信。通过 adapter/manifest 声明机器人能力，内置 mock 后端可无硬件试用。目前 10 个适配器中仅 SO-101 机械臂在真实硬件上运行过，其余为 mock 或仅描述；尚未实现跨真实机器人的团队协作。以 PyPI 包分发，Python 3.11+，Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 逐次调用机器人动词并在契约约束下执行（技能白名单、步数上限、人工确认门）
- 10 个机器人适配器，1 个（SO-101 臂）在真实硬件运行，其余为 mock
- 多机器人 Team 模式与 Robot Passport 互验机制
- 支持 Claude/OpenAI/Gemini 等 API 及 Ollama/vLLM/llama.cpp 本地模型，并提供 MCP 服务

## 适用场景

- 没有机器人时用 mock 在 60 秒内体验 agent 循环
- 用一句话让 SO-101 机械臂执行动作
- 通过 Claude MCP 在聊天中驾驶机器人
- 给机器人团队一个目标让各自 LLM 分工

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Roboglot is the communication layer between people and robots, and between robots themselves.
> L57: - **Bring any LLM.** Claude, OpenAI, Gemini, Grok, Mistral, DeepSeek, Cohere, Qwen, Kimi, GLM and Meta work over th

## 星数曲线

```mermaid
xychart-beta
    title "rokbenko/roboglot 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 300 --> 306
    line [301, 302, 305, 305]
```

2026-12-04 301 → 2026-12-12 305（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d31517f96285` · [字段定义](../../DATASET.md)*
