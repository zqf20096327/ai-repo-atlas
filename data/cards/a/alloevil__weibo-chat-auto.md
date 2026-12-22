# alloevil/weibo-chat-auto

⭐ 37 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/alloevil/weibo-chat-auto) · [官网](https://github.com/alloevil/weibo-chat-auto/releases/latest) · 个人维护 · 中文 README

**微博群聊消息自动归档的本地桌面应用，含 AI 摘要与问答**

通过 Puppeteer 抓取微博群聊消息，按日导出 JSON 归档，本地查看器提供跨日上下文阅读、发送人/日期/正文组合检索、来源核对导航、统计面板与桌面通知。AI 部分提供每日摘要与 Agentic 问答，从 AI 答案可返回原上下文。桌面版为 Tauri 原生应用，应用内扫码登录并自动持久化 cookie；当前仅提供 macOS Apple Silicon 安装包，其他平台可用 Web 版（Node 运行，归档需 Chrome）。应用未签名，macOS 首次启动需右键打开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动归档：多群配置、定时任务、增量分页抓取、按日 JSON 导出
- 组合检索：发送人+日期范围+多词正文匹配，可回原文并保留返回位置
- AI 每日摘要与 Agentic 问答，答案可返回检索结果与原上下文
- 原生桌面应用支持应用内扫码登录与 cookie 自动持久化

## 适用场景

- 自动留存微博群聊消息并按日归档检索
- 给群聊生成每日 AI 摘要并针对历史消息提问
- 本地可视化浏览群聊统计、上下文与引用来源

## 场景标签

`网页抓取` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L19: Turn Weibo group chats into a searchable local archive — as a **native desktop app** (in-app QR-code login, no manu
> L69: ||🤖 AI daily summaries + agentic Q&A|
> L83: > ⚠️ Currently **Apple Silicon (M1/M2/M3/M4) only** — there is no Intel or Windows/Linux build yet. The app is unsi

## 星数曲线

```mermaid
xychart-beta
    title "alloevil/weibo-chat-auto 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-22"]
    y-axis "stars" 35 --> 38
    line [36, 37, 37]
```

2026-11-23 36 → 2026-12-22 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a842ddf8373d` · [字段定义](../../DATASET.md)*
