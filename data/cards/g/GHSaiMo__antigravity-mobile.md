# GHSaiMo/antigravity-mobile

⭐ 310 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的 iOS/Android 原生移动伴侣客户端**

Multigravity 为 Google Antigravity AI Agent 提供移动端远程伴侣：实时会话、决策审批（Dynamic Island 一键 Allow/Deny）、多 Agent 工作流、5h/7d 配额组件与令牌消耗统计。架构为本机 Go 网关 mgy 通过 ConnectRPC 连接官方 Antigravity 运行时，中继走 mgy-e2ee-v1 端到端加密，不代理 API、不做账号池。提供 App Store/TestFlight、Android APK、PWA/桌面 Web 客户端，含离线 Demo Mode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Go 网关 mgy 经 ConnectRPC 直连官方 Antigravity 运行时，不暴露 OAuth 令牌
- APNs 推送与 Dynamic Island/Lock Screen Live Activity 高危命令审批
- 5h/周配额仪表、20 周令牌热力图与多账号切换
- iPhone Duo 折叠屏双栏适配与 20 语言界面

## 适用场景

- 离开电脑时通过手机审批 AI Agent 的高危命令
- 在移动端查看多 Agent 会话进度与配额消耗
- 远程切换多个 Antigravity 主机并保持配对

## 场景标签

 · 领域:AI Agent 工具/移动客户端

## 证据(README 行号)

> L7: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L9: > 🔒 **Self-Hosted E2EE Remote Control · Zero OAuth Exposure**: The local Go gateway talks directly to the official A

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7 --> 331
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232, 243, 256, 261, 269, 275, 283, 298, 304]
```

2026-11-26 34 → 2026-12-24 304（+270）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `31e49539ff2e` · [字段定义](../../DATASET.md)*
