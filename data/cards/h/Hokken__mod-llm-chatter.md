# Hokken/mod-llm-chatter

⭐ 105 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Hokken/mod-llm-chatter) · 个人维护

**为 AzerothCore 私服机器人提供 LLM 驱动的角色扮演对话**

AzerothCore WotLK 3.3.5a 的模块，配合 mod-playerbots 让自动机器人产生基于种族、职业、天赋与世界观设定的对话。机制包括：持久人格与背景故事生成（可在游戏内 /chatter addon 编辑）、3000+ 地区描述的环境感知、队伍互动、PvP/决斗反应、公会聊天与游戏内邮件；LLM 调用由独立 Python bridge 服务并发处理，worldserver 不阻塞等待。要求已运行的 AzerothCore + mod-playerbots 环境，Python 3.10+，通过配置文件指定 Provider 与模型，支持结构化 JSON 输出（需 jsonschema）。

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

- 持久人格、生成背景故事与共享记忆，可经游戏内 addon 查看与重生成
- 3000+ 地区/子区描述与附近生物、天气、节日等环境感知注入对话
- 非阻塞架构：LLM 调用由独立并发 Python bridge 处理
- 支持 JSON Schema 结构化输出并在本地校验响应

## 适用场景

- 给 AzerothCore 私服的 playerbots 配置能闲聊与角色扮演的队友
- 搭建有公会问候、环境吐槽和 PvP 反应的沉浸式服务器
- 用 Ollama 本地模型为机器人提供免费对话推理

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: A fantasy roleplay conversation engine for AzerothCore WotLK (3.3.5a) and mod-playerbots. It replaces the silence of
> L52: * **Non-blocking architecture**: LLM work runs in a separate, concurrent
> L88: |LLM Provider|Anthropic, OpenAI, Google Gemini, OpenRouter, Ollama, or any OpenAI-compatible server|

## 星数曲线

```mermaid
xychart-beta
    title "Hokken/mod-llm-chatter 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 97 --> 106
    line [98, 99, 101, 103, 104, 105, 105]
```

2026-12-03 98 → 2027-01-01 105（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4c9d7b1ead3e` · [字段定义](../../DATASET.md)*
