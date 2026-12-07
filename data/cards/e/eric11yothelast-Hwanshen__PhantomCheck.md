# eric11yothelast-Hwanshen/PhantomCheck

⭐ 44 · Kotlin · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/eric11yothelast-Hwanshen/PhantomCheck) · [官网](https://github.com/eric11yothelast-Hwanshen/PhantomCheck/releases/latest) · 个人维护 · 中文 README

**Android 防诈骗消息管理应用：AI 风险分析与备忘/待办**

Kotlin + Jetpack Compose 构建的 Android 应用，通过 NotificationListenerService 读取 LINE、Instagram、短信等通知内容而不触发已读回执；分析前先零 token 查询本地缓存、fraud.tw、Google Safe Browsing 等威胁情报；AI 分析支持多服务商配置与按用途路由，失败进入离线重试队列。功能覆盖笔记/待办、本地日历、AI 助手与主动简报。全本地存储，无账号系统；AI 功能需用户自行启用并配置第三方服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截通知预览而不触发已读，实时读取消息内容
- 零 token 威胁情报预检（URL/短链/加密货币地址，本地缓存+fraud.tw+Safe Browsing）
- 多服务商 AI 诈骗分析，按用途分配模型，离线重试队列
- 11 个桌面小组件与本地日历视图，AI 自动备忘

## 适用场景

- 拦截并预检 LINE/Instagram/短信中的诈骗链接与加密货币地址
- 从消息中自动生成备忘、待办与日程提醒
- 配置自有 API key 使用多 AI 服务商做诈骗风险分析

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: An intelligent Android anti-scam message management app: intercepts notification previews without triggering read re
> L22: - 🛡️ **Multi-Provider AI Scam Analysis, Per-Purpose Routing & Offline Retry Queue**: Supports multiple AI profiles 
> L26: - 🔗 **Linked Apps Hub, Declarative Blocked-Action Rerouting, Permission Hub & Scheduled Task Templates**: `LinkedAp

## 星数曲线

```mermaid
xychart-beta
    title "eric11yothelast-Hwanshen/PhantomCheck 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 27 --> 45
    line [28, 35, 39, 41, 43, 44, 44]
```

2026-11-26 28 → 2026-12-07 44（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0c2117b90776` · [字段定义](../../DATASET.md)*
