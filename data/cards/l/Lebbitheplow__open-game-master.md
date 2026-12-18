# Lebbitheplow/open-game-master

⭐ 117 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Lebbitheplow/open-game-master) · [官网](https://opengamemaster.com) · 个人维护

**本地运行的 AI 5e 跑团应用：AI 当 DM，服务器管规则**

在用户自己的机器上运行多人（或单人）5e 战役：AI Game Master 负责叙述与推进秘密故事线，服务端引擎负责骰子、生命值、法术位、状态等规则计算与校验，模型只能通过服务器验证的工具改动游戏状态。叙事模型可选本地模型（llama.cpp、Ollama、LM Studio、vLLM）、OpenAI/OpenRouter 等兼容 API，或已有订阅的 CLI agent（Codex、Claude Code 等）。提供 Docker 与源码两种服务器部署方式，桌面与 Android 应用可自行托管世界。本地模型要求至少 16 GB 显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 叙事模型可选本地模型、OpenAI 兼容 API 或 CLI agent 订阅
- 服务端引擎强制执行 5e 规则，模型数值被钳制并写入审计日志
- 秘密故事线、战争迷雾战斗地图、实时多人协作（SSE）
- 语音聊天、TTS、像素蓝牙骰子、加密本地 SQLite 存储

## 适用场景

- 和朋友在线上跑一场 5e 战役，AI 出 DM
- 断网环境下用本地模型进行私人跑团
- 真人当 DM 时用应用管理角色卡、骰子和地图
- 用自己的 Codex/Claude Code 订阅驱动叙事和配图

## 场景标签

 · 领域:游戏/TTRPG 工具

## 证据(README 行号)

> L17: **Open Game Master** runs multiplayer (and solo) 5e
> L19: AI you already have: **a local model** (llama.cpp, Ollama, LM Studio, vLLM), **an
> L107: You need **Node 22.18+, 24 or 26+** (or Docker) and **a storyteller**: a local

## 星数曲线

```mermaid
xychart-beta
    title "Lebbitheplow/open-game-master 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 83 --> 120
    line [86, 88, 89, 91, 95, 101, 103, 104, 105, 106, 108, 111, 113, 115, 117]
```

2026-11-19 86 → 2026-12-18 117（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cd3f09399a41` · [字段定义](../../DATASET.md)*
