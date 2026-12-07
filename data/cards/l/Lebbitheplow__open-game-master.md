# Lebbitheplow/open-game-master

⭐ 105 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Lebbitheplow/open-game-master) · [官网](https://opengamemaster.com) · 个人维护

**在本地或云端模型上运行 AI 游戏主持的 5e 桌游服务器**

自托管的 5e（SRD 5.1）多人/单人跑团服务器与桌面/Android 应用：由用户自选的 AI（本地模型 llama.cpp/Ollama/LM Studio/vLLM、OpenAI/OpenRouter 等 API key、或 Codex/Grok Build/Claude Code 等 CLI agent 订阅）担任叙事与主持；骰子、生命值、法术位等数值由服务器端约五十个引擎计算并钳制，模型只能通过服务器验证的工具改状态。支持卡牌式行动界面、战争迷雾地图、隐藏故事主线、语音聊天、工坊内容创作。MIT 许可，需 Node 22+ 或 Docker，本地模型要求至少 16 GB 显存与 64K 上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务器端引擎强制执行 5e 规则，模型叙述但从不拥有数值
- 本地模型（llama.cpp/Ollama/LM Studio/vLLM）或 API key 或 CLI agent 订阅三种接入方式
- 加密的本地 SQLite 存储，无云端账号、无遥测
- 程序生成战争迷雾地图，支持 ComfyUI/OpenAI/Codex 生成图像

## 适用场景

- 在自己的电脑上用本地模型跑 5e 团，数据不出机器
- 多人线上跑团，通过邀请码实时联机并共享战报地图
- 真人 GM 主持时用应用管理角色卡、骰子与地图

## 场景标签

 · 领域:游戏/桌面跑团工具

## 证据(README 行号)

> L23: campaigns with an AI Game Master, on your own machine. The narrator is whichever
> L29: and narrator; a stack of server-side engines enforces the 5e rules for both the
> L30: players and the GM. **The narrator never owns the numbers**: dice, hit points, spell slots, conditions, and the dea

## 星数曲线

```mermaid
xychart-beta
    title "Lebbitheplow/open-game-master 星数(近 11 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 83 --> 107
    line [85, 86, 88, 89, 91, 95, 101, 103, 104, 105, 105]
```

2026-11-16 85 → 2026-12-07 105（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `722aa175167b` · [字段定义](../../DATASET.md)*
