# Lebbitheplow/open-game-master

⭐ 198 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Lebbitheplow/open-game-master) · [官网](https://opengamemaster.com) · 个人维护

**本地运行的 AI 主持 5e 战役的多人跑团服务器与应用**

在自有机器上运行 5e（SRD 5.1）多人/单人战役的服务端与桌面/Android 应用：AI 主持叙事与扮演 NPC，服务器端约五十个引擎强制执行规则，骰点、生命值、法术位等数值由后端计算并审计，模型仅通过经校验的服务端工具修改游戏状态。叙事者可选本地模型、OpenAI 兼容 API 或 CLI agent 订阅；本地模型要求至少 16 GB 显存与 64K 上下文窗口。提供角色卡、战争迷雾地图、语音聊天、工坊内容编辑与插件/Addon 机制。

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

- 叙事者可选本地模型（llama.cpp/Ollama/LM Studio/vLLM）、API key 或 CLI agent 订阅
- 服务器端引擎强制执行 5e 规则，AI 无法直接改数值
- 隐藏故事主线、滚动摘要记忆与程序化迷雾战图
- 加密本地 SQLite 存储，无云端账户与遥测

## 适用场景

- 朋友间用 AI 主持人开 5e 多人线上团
- 本地图形卡上离线私密跑团
- 人类 GM 用它管规则、骰子和战图
- 自建战役世界包与自创职业、NPC、遭遇

## 场景标签

 · 领域:游戏/TRPG 虚拟跑团工具

## 证据(README 行号)

> L17: **Open Game Master** runs multiplayer (and solo) 5e
> L24: and narrator; a stack of server-side engines enforces the 5e rules for both the
> L64:  A local model (llama.cpp, Ollama, LM Studio, vLLM; gpt-oss-20b on a 16 GB gaming card), an API key (OpenAI, OpenRo

## 星数曲线

```mermaid
xychart-beta
    title "Lebbitheplow/open-game-master 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 79 --> 208
    line [89, 91, 95, 101, 103, 104, 105, 106, 108, 111, 113, 115, 117, 157, 168, 180, 186, 194, 198]
```

2026-11-25 89 → 2026-12-24 198（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `657aaee32f5d` · [字段定义](../../DATASET.md)*
