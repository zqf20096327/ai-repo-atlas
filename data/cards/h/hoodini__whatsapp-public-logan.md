# hoodini/whatsapp-public-logan

⭐ 91 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/hoodini/whatsapp-public-logan) · [官网](https://yuv.ai) · 个人维护

**管理 WhatsApp 社区的开源 AI 机器人：去垃圾消息、每日摘要、安息日锁群**

基于 Node.js 22 + TypeScript 的 WhatsApp 社区机器人，本体不包含 WhatsApp 客户端，通过 HTTP 与 websocket 连接运行 GOWS 引擎的 WAHA 容器。功能包括逐条消息垃圾检测（删除并黑名单、扫描图片二维码、入群审核）、按群生成文字与语音每日摘要及每周亮点、按犹太历在安息日与节日期间自动切为仅管理员并静默、被 @ 时结合近期上下文以群语言回答、转录语音留言、自述运行状态，并提供收发消息/广播/锁群/健康检查的 REST API。作者运行于数千成员规模社群。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 垃圾消息检测：删除、移除发送者并维护跨群共享黑名单
- 按群生成文字与语音每日摘要、每周亮点
- 按城市犹太历自动安息日锁群与静默
- Telegram 与 WhatsApp 频道双向转发（需自建桥接，默认关闭）

## 适用场景

- 为 WhatsApp 社群自动清理垃圾消息并审核入群请求
- 给错过消息的成员生成每日讨论摘要
- 宗教节日期间自动将群组切为仅管理员

## 场景标签

`聊天机器人` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5:  An open-source AI bot that looks after a WhatsApp community.
> L6:  It removes spam, answers when someone calls it, writes the daily summary, and locks the groups for Shabbat.
> L46:     WAHA -- "events (websocket)" --> L["Logan<br/>Node.js + TypeScript"]

## 星数曲线

```mermaid
xychart-beta
    title "hoodini/whatsapp-public-logan 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 89 --> 92
    line [90, 91, 91]
```

2026-12-16 90 → 2026-12-23 91（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d2a8442ca972` · [字段定义](../../DATASET.md)*
