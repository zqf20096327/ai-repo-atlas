# shasankp000/AI-Player

⭐ 154 · Java · GPL-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/shasankp000/AI-Player) · [官网](https://shasankp000.github.io/AI-Player-Website/) · 个人维护

**给 Minecraft 添加可对话、可自主行动的智能第二玩家**

Fabric Mod（基于 Carpet mod 内部代码），在 Minecraft 中生成一个服务端侧 bot：支持自然语言对话（NLP 系统）、跟随玩家远征、物品交易、自主领任务在世界中移动、心情与人格系统。LLM 接入层支持任意 OpenAI 兼容端点，自动在 Chat Completions 与 Responses API 间回退；内置带数据库与网络搜索的 RAG 系统降低 Minecraft 事实性幻觉。作者声明非商业化产品，单人维护，进度自述 75.5%，无寻路问题的修复方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容任意 OpenAI API 标准 provider，自动回退 Chat Completions / Responses API
- bot 具备跟随、交易、自主任务分配与心情人格系统
- 内置 RAG + 网络搜索（Gemini/Serper/Brave）以提供 Minecraft 事实信息
- 本地 Llama 模型可通过 LM Studio 或 llama.cpp server 接入

## 适用场景

- 单人玩 Minecraft 时和 AI bot 聊天做伴、一起探索
- 用本地 Llama 模型离线驱动 bot 行为与对话
- 让 bot 自主领任务在世界里活动像第二玩家

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L38: A minecraft mod which aims to add a "second player" into the game which will actually be intelligent.
> L95: AI-Player no longer requires ollama to be exclusively used and installed, instead it's now compatible with any Open
> L233: ### Rewritten RAG & Database System (with Web Search)

## 星数曲线

```mermaid
xychart-beta
    title "shasankp000/AI-Player 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-17"]
    y-axis "stars" 151 --> 155
    line [152, 153, 152, 153, 154, 154]
```

2026-11-18 152 → 2026-12-17 154（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6003aaf7ca51` · [字段定义](../../DATASET.md)*
