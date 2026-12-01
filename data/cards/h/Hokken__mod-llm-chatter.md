# Hokken/mod-llm-chatter

⭐ 98 · Python · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/Hokken/mod-llm-chatter) · 个人维护

**给 AzerothCore 服务器机器人生成角色扮演对话的 LLM 模块**

AzerothCore（WotLK 3.3.5a）的 C++ 模块，为 mod-playerbots 机器人提供基于 LLM 的角色扮演对话。每个机器人拥有种族/职业/天赋塑造的稳定人格、生成式背景故事与共享经历记忆，并具备区域 lore、附近生物、天气、PvP 事件等世界感知。LLM 调用运行在独立 Python 桥接服务中，worldserver 非阻塞交付回复。配置 Provider/Model/API key 后编译安装，支持 Docker 或手动方式。依赖已运行的 AzerothCore + mod-playerbots 服务器与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人人格、背景故事与记忆的持久化，可通过配套 WoW 插件 /chatter 在游戏内编辑
- 3000+ 区域描述的世界感知与战斗、PvP、公会聊天等多场景对话触发
- 非阻塞架构：LLM 调用由并发 Python 桥接服务处理
- 支持 Anthropic/OpenAI/Google/OpenRouter/Ollama 及任意 OpenAI 兼容服务器，可选 JSON Schema 结构化输出校验

## 适用场景

- 自建魔兽私服上让机器人伙伴有性格地陪玩对话
- 跑团式体验：队伍机器人在副本、战场中互相闲聊并记住共同经历
- 用本地 Ollama 模型零 API 费用跑机器人聊天

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: A fantasy roleplay conversation engine for AzerothCore WotLK (3.3.5a) and mod-playerbots. It replaces the silence of
> L52: * **Non-blocking architecture**: LLM work runs in a separate, concurrent
> L88: |LLM Provider|Anthropic, OpenAI, Google Gemini, OpenRouter, Ollama, or any OpenAI-compatible server|

## 星数曲线

```mermaid
xychart-beta
    title "Hokken/mod-llm-chatter 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-29", "2026-12-01"]
    y-axis "stars" 83 --> 104
    line [100, 102, 103, 84, 98, 97, 98, 99, 97, 98, 98]
```

2026-10-29 100 → 2026-12-01 98（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `6ef39b91e373` · [字段定义](../../DATASET.md)*
