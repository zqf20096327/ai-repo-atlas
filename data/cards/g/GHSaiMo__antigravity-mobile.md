# GHSaiMo/antigravity-mobile

⭐ 261 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity 智能体的原生移动端伴侣与远程管理工具**

为 Google Antigravity AI Agent 提供配套的移动端与远程访问层：本地 Go 网关 mgy 通过官方 ConnectRPC 协议直连桌面版 Antigravity，移动客户端经零知识 E2EE 中继访问。功能覆盖会话实时对话、高危命令审批推送（APNs/FCM）、多智能体工作流看板、5h/7d 配额监控与 Token 历史图表。iOS 上架 App Store，Android 提供 APK，另有 PWA/桌面工作台。依赖用户本机已运行正版 Antigravity。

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

- 本地 Go 网关 mgy 经官方 ConnectRPC 直连桌面 Antigravity，不提取 OAuth 凭据
- 远程链路强制 mgy-e2ee-v1 端到端加密，支持自建中继与 IPv6 直连
- 灵动岛/锁屏实时活动审批推送与 5h/7d 配额小组件
- 四端覆盖：iOS 原生（SwiftUI）、Android（Compose）、PWA 与桌面工作台

## 适用场景

- 在手机上远程审批智能体的高危命令与关键决策
- 实时监控上下文水位与配额消耗
- 在移动端查看与推进多智能体并行工作流

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L7: > 🔒 **本机官方直连 · 零凭据提取**：本地 Go 网关通过官方本地 **ConnectRPC** 协议直连你电脑上运行的正版 Antigravity，**绝不提取 Google OAuth 凭据、非第三方 API 转发、不做
> L163: |**本地网关 (`mgy`)**|Go 单一二进制 (`cmd/gateway` / `internal/`)|实例自愈发现、E2EE 中继/WS/ConnectRPC 代理、FTS5 检索、配额与通知引擎|

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 12 --> 283
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232, 243, 256, 261]
```

2026-11-26 34 → 2026-12-19 261（+227）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `15db7f0c6708` · [字段定义](../../DATASET.md)*
