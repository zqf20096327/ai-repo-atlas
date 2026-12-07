# GHSaiMo/antigravity-mobile

⭐ 119 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的开源移动伴侣客户端**

Multigravity 为 Google Antigravity AI Agent 提供原生 iOS/Android 客户端与网页端，通过本地 Go 网关 `mgy` 经官方 ConnectRPC 协议直连电脑上的 Antigravity，支持实时对话、高危命令审批、多智能体工作流看板、5h/7d 配额仪表盘、灵动岛与锁屏实时活动、全双工语音通话。远程链路使用零知识 E2EE 加密与多地域中继池，提供 App Store/TestFlight/APK/自签侧载与 PWA 多种获取方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Go 网关 mgy 经官方 ConnectRPC 直连本机 Antigravity，不提取 OAuth 凭据
- 灵动岛/锁屏一键审批与 APNs 推送、5h/7d 配额小组件
- mgy-e2ee-v1 零知识端到端加密与多地域中继池、自建中继与 Tailscale 支持
- iOS (SwiftUI) / Android (Jetpack Compose) / PWA / 桌面工作台四端与五语界面

## 适用场景

- 在手机上远程审批 AI Agent 的高危命令与关键决策
- 移动端监控 5h/每周配额与上下文水位并多账号切换
- 离席时通过灵动岛/锁屏处理 Agent 审批推送
- 管理多智能体工作流与后台任务终端日志

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L11: > 🔒 **本机官方直连 · 零凭据提取**：本地 Go 网关通过官方本地 **ConnectRPC** 协议直连你电脑上运行的正版 Antigravity，**绝不提取 Google OAuth 凭据、非第三方 API 转发**
> L155: 手机端 (iOS / Android / PWA) ──[LAN / Tailscale / Zero-Knowledge E2EE Relay / Cloudflare HTTPS]──▶ mgy Go 网关 ──▶ Anti

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 26 --> 127
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119]
```

2026-11-26 34 → 2026-12-07 119（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `50763fb5b78d` · [字段定义](../../DATASET.md)*
