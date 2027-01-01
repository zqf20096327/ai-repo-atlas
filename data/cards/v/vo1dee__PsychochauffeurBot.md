# vo1dee/PsychochauffeurBot

⭐ 12 · Python · 推送 2026-12-28 · [GitHub](https://github.com/vo1dee/PsychochauffeurBot) · [官网](http://vo1dee.com) · 个人维护

**Telegram 群组机器人：媒体下载、天气查询、GPT 对话与语音转录**

面向 Telegram 聊天场景的 Python 机器人：从 TikTok/YouTube/Twitter 等平台下载视频图片（上限 50MB）、提供带 AI 建议的天气与地磁活动查询、GPT 聊天（/ask）与消息摘要（/analyze，含 24 小时缓存）、基于 Speechmatics 的语音消息转录、URL 缩短与键盘布局翻译等实用功能。支持 /private 模式隐藏昵称，提供全局/个人/群组三级配置。需自备 Telegram Bot Token、OpenRouter API Key，默认以 Docker 启动 PostgreSQL 数据库后本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多平台视频/图片下载（TikTok、YouTube Shorts、Twitter/X、Twitch 等，50MB 上限）
- GPT-4-mini 聊天、消息摘要与图片分析，OpenRouter 接入
- Speechmatics 语音与视频笔记消息转录（/speech 开关）
- 分析结果缓存（默认 24h TTL）与 /private 隐私模式

## 适用场景

- 在群聊里直接下载社交媒体视频和图片
- 让机器人在群里回答问题、总结消息
- 把语音消息自动转成文字发到聊天
- 查询天气、太阳活动和地磁状态

## 场景标签

`聊天机器人` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L25: - **GPT Features**:
> L187: |`OPENROUTER_API_KEY`|Yes|OpenRouter API Key|

## 星数曲线

```mermaid
xychart-beta
    title "vo1dee/PsychochauffeurBot 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-03 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5626fc478c8b` · [字段定义](../../DATASET.md)*
