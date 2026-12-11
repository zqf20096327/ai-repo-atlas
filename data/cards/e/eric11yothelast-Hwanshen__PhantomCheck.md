# eric11yothelast-Hwanshen/PhantomCheck

⭐ 45 · Kotlin · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/eric11yothelast-Hwanshen/PhantomCheck) · [官网](https://github.com/eric11yothelast-Hwanshen/PhantomCheck/releases/latest) · 个人维护 · 中文 README

**安卓反诈骗消息管理应用：通知拦截与 AI 风险分析**

基于 Kotlin 与 Jetpack Compose 的 Android 反诈骗消息管理应用，通过 NotificationListenerService 拦截 LINE、Instagram、SMS 等通知预览且不触发已读回执。核心链路为：零配额的公开威胁情报预检（本地缓存、fraud.tw、Google Safe Browsing、可选 PhishTank/Chainabuse），再进入多供应商 AI 诈骗分析，命中即触发警报中心。本地功能包括笔记/待办、AI 自动备忘、11 种桌面小部件、日历视图与 AI 助手（RAG、网络搜索、健康摘要）。全本地存储，无服务器与遥测；AI 分析需用户自行配置第三方服务。要求 Android 8.0+。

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

- 通知拦截预览不触发已读回执（NotificationListenerService）
- 零配额威胁情报预检：URL、短链、加密货币地址比对 fraud.tw 与 Google Safe Browsing 等
- 多 AI 供应商配置（Mistral/OpenAI/Groq/OpenRouter/Gemini/DeepSeek）与按用途模型路由、离线重试队列
- 100% 本地存储架构，无账号系统与遥测

## 适用场景

- 拦截并分析消息应用通知中的诈骗链接与加密货币地址
- 从 SMS 与通知自动生成备忘、待办与日程提醒
- 管理白名单、关键词过滤与按应用的通知去重
- 需要不触发已读的场景下预览消息通知

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: An intelligent Android anti-scam message management app: intercepts notification previews without triggering read re
> L22: - 🛡️ **Multi-Provider AI Scam Analysis, Per-Purpose Routing & Offline Retry Queue**: Supports multiple AI profiles 

## 星数曲线

```mermaid
xychart-beta
    title "eric11yothelast-Hwanshen/PhantomCheck 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 27 --> 46
    line [28, 35, 39, 41, 43, 44, 45, 45]
```

2026-11-26 28 → 2026-12-11 45（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b87c70d19338` · [字段定义](../../DATASET.md)*
