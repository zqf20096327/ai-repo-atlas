# 657kbps/quota-widget

⭐ 20 · Kotlin · 推送 2026-12-03 · [GitHub](https://github.com/657kbps/quota-widget) · [官网](https://657kbps.github.io/quota-widget/) · 个人维护 · 中文 README

**Android 桌面小部件套件：一览监控 AI API 余额与订阅配额**

开源 Android 应用与桌面小部件套件，用于在主屏幕上查看多个 AI API 账户余额与订阅用量窗口。支持 12 个服务来源的配额读取，每个来源标注展示项（5 小时/周/月用量、余额等）与认证方式（API key、内嵌 WebView OAuth、区域选择）。小部件提供 Standard/Compact/Overview 三种布局，经 WorkManager 以 15 分钟至 24 小时周期后台刷新，凭据以 Google Tink 加密后存入 DataStore。提供 GitHub Releases APK 安装，支持 Gradle 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 12 个 AI 服务来源的余额与订阅配额监控（DeepSeek、Codex、Kimi Code、Zhipu Coding Plan 等）
- 三种小部件布局，WorkManager 可配置周期后台刷新（15 分钟至 24 小时）
- API key 与会话令牌经 Google Tink 加密存储
- 内嵌 WebView 自动捕获 OAuth 回调，支持 7 种语言的本地化界面

## 适用场景

- 在 Android 主屏上一眼查看多个 AI 订阅的剩余配额与重置时间
- 同时监控 DeepSeek 等多个 API 账户余额
- 订阅制编码服务的用量超限提醒与手动刷新

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L11:  An open-source Android app and home-screen widget suite for monitoring AI API balances and subscription quotas at 
> L29: - **Multi-Provider Monitoring**: Track account balances and subscription usage windows across DeepSeek, OpenCode Go

## 星数曲线

```mermaid
xychart-beta
    title "657kbps/quota-widget 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-30", "2026-12-17", "2026-12-21"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-22 17 → 2026-12-21 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5c967f74a978` · [字段定义](../../DATASET.md)*
