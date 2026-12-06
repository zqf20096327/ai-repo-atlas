# eric11yothelast-Hwanshen/PhantomCheck

⭐ 44 · Kotlin · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/eric11yothelast-Hwanshen/PhantomCheck) · [官网](https://github.com/eric11yothelast-Hwanshen/PhantomCheck/releases/latest) · 个人维护 · 中文 README

**面向 Android 用户的本地防诈骗短信与通知管理应用**

基于 Kotlin 与 Jetpack Compose 的 Android 反诈骗消息管理应用：通过 NotificationListenerService 在不触发已读回执的情况下读取 LINE、Instagram、短信等通知内容，提供关键词过滤、AI 风险分析、诈骗警报中心与短信自动回复。分析前先做零 token 威胁情报预检（URL/短链/加密货币地址比对 fraud.tw、Google Safe Browsing 等）。采用 100% 本地存储，无专有服务器与账号系统；AI 分析仅在用户配置第三方服务后联网。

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

- 不触发已读回执的通知拦截与预览
- 零 token 威胁情报预检：URL、短链、加密货币地址依次比对本地缓存与公共情报源
- 多提供商 AI 诈骗分析，支持按用途分配模型与离线重试队列
- AI 自动备忘、待办、智能打标与白名单规则管理

## 适用场景

- 拦截并预判来自 LINE/Instagram/短信的诈骗消息
- 从通知与短信中自动生成备忘、待办与提醒
- 在不打开原应用的前提下阅读消息避免已读回执

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: An intelligent Android anti-scam message management app: intercepts notification previews without triggering read re
> L9: This app uses a 100% local storage architecture with no proprietary servers, no account system, and no telemetry tra
> L22: - 🛡️ **Multi-Provider AI Scam Analysis, Per-Purpose Routing & Offline Retry Queue**: Supports multiple AI profiles 

## 星数曲线

```mermaid
xychart-beta
    title "eric11yothelast-Hwanshen/PhantomCheck 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 27 --> 45
    line [28, 35, 39, 41, 43, 44, 44]
```

2026-11-26 28 → 2026-12-06 44（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3790c6081d55` · [字段定义](../../DATASET.md)*
