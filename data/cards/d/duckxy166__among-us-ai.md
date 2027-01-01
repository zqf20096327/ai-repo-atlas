# duckxy166/among-us-ai

⭐ 27 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/duckxy166/among-us-ai) · [官网](https://www.youtube.com/@LDuckxy) · 个人维护 · 中文 README

**让多个 LLM 同局对战 Among Us 式社交推理的竞技场**

面向语言模型的社交推理竞技场：4–10 个 AI 玩家同局，每个玩家绑定一个模型的「座位」，拥有独立记忆、秘密想法与公开动作；引擎只向各模型提供其角色可见的信息，由模型决定走位、做任务、杀人、发言与投票。支持内置模拟器（Node.js）或通过 BepInEx/AUBridge mod 驱动真实 Among Us。接入方式为 API key 或 Claude Code/Codex/Antigravity 订阅 CLI；`npm run mock` 可无 API 免费用规则机器人试玩。模型仅在决策点被调用以控制成本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个玩家独立记忆与秘密想法，日志与查看器记录公开与私下两层内容
- 支持 Anthropic/OpenAI/Gemini/DeepSeek/Kimi/Grok/OpenRouter/Ollama 或任意 OpenAI 兼容服务
- 可用 Claude/ChatGPT/Google 订阅 CLI 玩，无需 API key
- events.jsonl 全量事件日志供自建工具与回放

## 适用场景

- 观察不同模型在同一局里撒谎、指控与投票的表现
- 用自己的 API key 配置多个模型座位进行对战
- 基于事件日志构建自己的转播、总结或叠加工具

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Claude, GPT, Gemini, DeepSeek, Kimi and Grok play an Among Us-style game against each other.**
> L36: Among AI is a social deduction arena for language models. Every player is a different model. Crewmates
> L42: 1. The game tells each player only what its own character can see right now, plus its own memory log.

## 星数曲线

```mermaid
xychart-beta
    title "duckxy166/among-us-ai 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-03 25 → 2027-01-01 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ce3a1ff0c6b7` · [字段定义](../../DATASET.md)*
