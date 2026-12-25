# Lincb522/chaichai-bot

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Lincb522/chaichai-bot) · 个人维护 · 中文 README

**混在 Telegram 群里像真人群友一样闲聊的柴犬 Bot**

以 Python 标准库与内置 SQLite（FTS5）实现的 Telegram 群聊机器人，零第三方依赖，可接入任意 OpenAI 兼容模型接口。核心机制包括：输出层清理大模型套话以短句接话、全历史消息的增量提炼与跨纪元回溯形成事实/攻略/老梗分层记忆、群友深度画像与纠偏指令、群里用自然语言现场教学新技能。内置单文件 Web 管理后台，支持人设切换、贴纸斗图、联网搜索查证、爬楼总结、天气、知识库等功能。限制：需要自备 Telegram Bot Token 与 LLM API 配置。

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

- 零第三方依赖，仅用 Python 标准库与内置 SQLite（FTS5）
- 跨全历史双阶段蒸馏记忆与群友深度画像（/ccme、/ccfixme）
- 群里用大白话现场教学新技能，无需写代码或定义命令
- 内置单文件 Web 管理后台，热修改人设、模型与搜索源

## 适用场景

- 给 Telegram 群里添一个会闲聊搭话、记住老梗和讨论结论的机器人
- 群友用自然语言给它添加新技能而不改代码
- 长期运行的社群做爬楼总结、活跃统计与知识库沉淀

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  混在 Telegram 群里的熟人柴犬群友，不是一问一答的客服机器人。
> L25: 整个项目只用了 Python 标准库和内置 SQLite，没有 `requirements.txt`，自带一个单文件 Web 管理后台。拷到任何装了 Python 的机器上，填好 Bot Token 和任意 OpenAI 兼容模型
> L147: |`LLM_BASE_URL`|是|OpenAI 兼容接口地址，例如 `https://api.openai.com/v1`、DeepSeek、OpenRouter 或本地 Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "Lincb522/chaichai-bot 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `2f28f540a5e7` · [字段定义](../../DATASET.md)*
