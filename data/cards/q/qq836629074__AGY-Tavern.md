# qq836629074/AGY-Tavern

⭐ 60 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/qq836629074/AGY-Tavern) · 个人维护 · 中文 README

**零依赖本地 AI 角色扮演/跑团引擎，兼容 SillyTavern**

纯 Python 标准库实现的本地 AI 互动引擎，双形态：/m 极简书架阅读器支持 epub/docx 等格式直读并从任意章节切入互动跑团；完整工作台提供 SillyTavern V2/V3 兼容角色卡、世界书、Galgame 舞台、创意工坊与 AI 管家。通过前缀缓存策略降低多轮对话费用，存档与 Key 全部留存本机。Windows 免装便携版与 Android 离线 APK 分发，需自行配置 LLM API。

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

- 兼容 SillyTavern V2/V3 JSON/PNG 角色卡、预设与正则
- system_prompt 静态化 + 尾部挂载实现 97%+ 前缀缓存命中
- 小说直读与任意章节一键穿书开团，10% 预蒸 + 实时微蒸馏
- Windows 双击便携运行与 Android 离线 APK（内置 Python）

## 适用场景

- 用 SillyTavern 角色卡在本地跑团玩角色扮演
- 读小说读到某章直接切入互动剧情
- 在 Android 手机离线游玩 AI 剧场
- 用 AI 管家一句话生成剧本或角色卡

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L22: **AGY-Tavern** 是一套面向小说读者、角色扮演玩家与创作者的 **双形态本地 AI 互动引擎**：
> L55: |**🌌 双引擎直连 & 全能 AI 管家**|原生兼容 OpenAI 协议（DeepSeek / GLM / OpenRouter / 中转站）、Gemini、Claude、Ollama，并支持 **反重力 `agy` CLI 

## 星数曲线

```mermaid
xychart-beta
    title "qq836629074/AGY-Tavern 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 44 --> 61
    line [45, 46, 49, 51, 53, 54, 55, 58, 59, 60]
```

2026-12-18 45 → 2027-01-01 60（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6033a602ab8f` · [字段定义](../../DATASET.md)*
