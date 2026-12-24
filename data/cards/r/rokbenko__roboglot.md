# rokbenko/roboglot

⭐ 304 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/rokbenko/roboglot) · [官网](https://pypi.org/project/roboglot/) · 个人维护

**用自然语言经 LLM 驱动并协调多台机器人**

作为人与机器人、机器人与机器人之间的通信层：用户从终端或 Claude 给出自然语言目标，LLM 作为「大脑」逐步调用机器人自身的技能（verbs）执行任务，并受允许清单、步数上限、人工确认等契约约束。支持单机与团队模式（各配 LLM 并分工），机器人可携带签名护照互相验证后通信。提供 8 个机器人适配器，仅 SO-101 机械臂在真实硬件上运行过，其余为 mock 后端；支持云端 API 与本地 LLM。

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

- LLM 逐动词调用机器人技能的 agent 循环，带允许清单与人工确认门控
- 8 个机器人适配器，每个均提供 mock 后端，无需实体机器人即可运行
- MCP 服务端可直接从 Claude 对话驱动机器人
- 本地 LLM 经 Ollama/vLLM/llama.cpp/LM Studio 免 key 运行

## 适用场景

- 让 SO-101 机械臂按一句话目标执行动作
- 没有实体机器人时用 mock 体验 agent 循环
- 通过 Claude 对话控制机器人
- 给多台机器人同一目标让它们分工协作

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Roboglot is the communication layer between people and robots, and between robots themselves.
> L56: - **Talk to one robot.** Give it a goal like *"find the ball and kick it"*. An LLM picks one of the robot's own ski
> L60: - **Bring any LLM.** Claude, OpenAI, Gemini, Grok, Mistral, DeepSeek, Cohere, Qwen, Kimi, GLM and Meta work over th

## 星数曲线

```mermaid
xychart-beta
    title "rokbenko/roboglot 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 300 --> 307
    line [301, 302, 305, 306, 305, 304, 304]
```

2026-12-04 301 → 2026-12-24 304（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `02116eda61c5` · [字段定义](../../DATASET.md)*
