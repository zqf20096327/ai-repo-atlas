# iamarxs/AnyWorld

⭐ 46 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/iamarxs/AnyWorld) · 个人维护

**多人浏览器文字冒险游戏，AI 担任地下城主生成剧情**

基于 Python/FastAPI 的多人浏览器文字冒险游戏：主机玩家描述场景，各玩家用自己的话输入行动，AI 将所有选择编织为连续叙事并每回合描述结果。支持秘密行动（公开与私下动作分离）、与 AI 私聊（OOC 消息）、隐藏角色目标、基于百分比/触发的随机事件规则、场景保存与历史导出（JSONL）。后端可接本地 llama.cpp 或 OpenAI API，提供 Docker compose 与直接 Python 两种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 担任地下城主，按回合解析所有玩家行动生成叙事
- 秘密行动与私有消息：仅本人可见的私下动作、私聊与隐藏目标
- 本地 llama.cpp 或 OpenAI 两种后端，Docker compose 一键部署
- 场景保存/加载、公共历史搜索与 JSONL 导出

## 适用场景

- 和朋友在浏览器里协作玩文字冒险 RPG
- 用本地模型离线跑一局多人跑团
- 开一局带隐藏目标或秘密行动的推理向剧情游戏

## 场景标签

 · 领域:游戏/交互式叙事

## 证据(README 行号)

> L5: A multiplayer text adventure where you never have to roll dice or keep score — just write what your
> L52: 3. When everyone has joined, the host selects **Start Game**. The AI writes the
> L40: **llama.cpp** runs an AI model on your computer. **OpenAI** runs the model on its

## 星数曲线

```mermaid
xychart-beta
    title "iamarxs/AnyWorld 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-29", "2026-12-13", "2026-12-18", "2026-12-20"]
    y-axis "stars" 41 --> 47
    line [42, 43, 44, 45, 46, 46]
```

2026-11-21 42 → 2026-12-20 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `338caa0a2c79` · [字段定义](../../DATASET.md)*
