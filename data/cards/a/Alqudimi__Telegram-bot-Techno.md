# Alqudimi/Telegram-bot-Techno

⭐ 21 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Alqudimi/Telegram-bot-Techno) · 个人维护

**基于 Gemini 的 Telegram 群组管理机器人**

以 python-telegram-bot 构建的 Telegram 群组管理机器人，提供成员管理（欢迎、验证、封禁/禁言、积分）、内容过滤（反垃圾、链接与违禁词过滤、防刷屏）、管理面板、统计报告、定时消息、多语言（8 种）与数据备份等功能，README 称含 100+ 功能与 70+ 特性。AI 部分接入 Google Gemini API，用于智能问答、情感分析、长对话摘要与不当内容检测。部署需 Python 3.11+、PostgreSQL（测试可用 SQLite）、Telegram Bot Token 与 Gemini API Key，支持源码运行、systemd 与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Google Gemini 实现问答、情感分析、对话摘要与内容检测
- 成员管理与内容过滤：验证、封禁/禁言、反垃圾、防刷屏、违禁词
- Telegram 内交互式管理面板与活动统计报告
- 8 种多语言支持、定时消息、数据备份与恢复

## 适用场景

- 管理 Telegram 群组的成员与权限
- 为群组开启反垃圾与违禁内容过滤
- 让 AI 回答群内提问并总结长对话
- 在 Linux 服务器上以 systemd 或 Docker 部署机器人

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: **تيكنو** هو بوت تيليجرام متقدم ومتكامل لإدارة المجموعات بذكاء اصطناعي. يوفر أكثر من 100 وظيفة و 70 ميزة فريدة لإدار
> L25: ### 🤖 الذكاء الاصطناعي (Gemini AI)
> L17: ### 🛡️ تصفية المحتوى والحماية

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/Telegram-bot-Techno 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-23"]
    y-axis "stars" 17 --> 22
    line [18, 19, 21, 21]
```

2026-12-04 18 → 2026-12-23 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7bd96f5257ef` · [字段定义](../../DATASET.md)*
