# alloevil/weibo-chat-auto

⭐ 37 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/alloevil/weibo-chat-auto) · [官网](https://github.com/alloevil/weibo-chat-auto/releases/latest) · 个人维护 · 中文 README

**微博群聊消息自动归档桌面应用，附 AI 摘要与问答**

通过 Puppeteer 抓取微博群聊消息并按日导出 JSON 的自托管归档工具，提供两种形态：Tauri 原生桌面应用（应用内扫码登录、自动持久化 cookie）与本地 Web 查看器。查看器支持多群管理、定时归档、组合检索（发送人+日期+多词）、跨天上下文、引用溯源核对、统计面板与图片代理。AI 部分为每日摘要与 Agentic 问答，且明确声明不依赖向量数据库或额外模型调用。目前桌面版仅支持 Apple Silicon，其他平台使用 Web 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 应用内扫码登录，自动提取并持久化 HttpOnly cookie
- 组合检索：发送人+日期范围+多词正文匹配，去重分页
- AI 每日摘要与 Agentic 问答，不增加模型调用、无向量数据库
- 引用溯源与'核对原文'机制，多候选来源保持可见的歧义标注

## 适用场景

- 长期自动归档微博群聊历史并在本地搜索
- 查看群聊某条消息的前后上下文与引用来源
- 让 AI 生成群聊每日摘要或针对群内容提问

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: Turn Weibo group chats into a searchable local archive — as a **native desktop app** (in-app QR-code login, no manu
> L73: ||🤖 AI daily summaries + agentic Q&A|
> L87: > ⚠️ Currently **Apple Silicon (M1/M2/M3/M4) only** — there is no Intel or Windows/Linux build yet. The app is unsi

## 星数曲线

```mermaid
xychart-beta
    title "alloevil/weibo-chat-auto 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-12", "2026-12-23"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-24 36 → 2026-12-23 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6a9c093a6b48` · [字段定义](../../DATASET.md)*
