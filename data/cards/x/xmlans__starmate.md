# xmlans/starmate

⭐ 3 · Kotlin · GPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/xmlans/starmate) · [官网](https://starmate.xmyun.org/) · 个人维护 · 中文 README

**Android 本地隐私 AI 伴侣应用，自带 API key 即用**

跑在 Android 上的 BYOK AI 伴侣应用：通过 OpenAI 兼容接口与 Anthropic 原生接口连接用户自配的模型服务，聊天、记忆、日记数据全部仅存本地，无后端服务器。核心机制包括会淡忘的长期记忆管理、定时主动消息（免打扰时段与每日次数上限）、夜间日记生成、TTS 语音条、需授权的本地工具（天气/日历/闹钟/Health Connect）与 Tavily/高德联网。分正式/Beta/Google Play 三版本，Beta 独有手机操作功能且禁止银行支付类应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 架构：无服务器，API key 用 Android Keystore 加密保存
- 长期记忆可查看/修改/置顶/删除，久不提的琐事会淡忘
- 主动消息调度与 Tavily 搜索、高德地图联网能力
- Beta 版提供受限的手机操作（银行/支付/券商类应用禁止）

## 适用场景

- 在 Android 手机上养一个数据不出本地的 AI 伴侣
- 用自己已有的 DeepSeek/OpenRouter 等 API key 驱动陪伴聊天
- 让 AI 伴侣读取本地天气、日程、睡眠步数等上下文

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: 跑在 Android 上的 AI 伴侣。使用你自己的模型 API key，没有服务器：聊天、记忆、日记都只存在你的手机上。
> L13: - **聊天**：支持 OpenAI 兼容接口（OpenAI、DeepSeek、MiniMax、硅基流动、OpenRouter、Gemini 等）和 Anthropic 原生接口。
> L86: |`core/engine`|对话引擎、提示词组装、工具调用|

## 星数曲线

```mermaid
xychart-beta
    title "xmlans/starmate 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a5d551acb019` · [字段定义](../../DATASET.md)*
