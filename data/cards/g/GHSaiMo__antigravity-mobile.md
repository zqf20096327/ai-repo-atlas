# GHSaiMo/antigravity-mobile

⭐ 275 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的移动端远程伴侣：对话、审批与配额监控**

为 Google Antigravity AI Agent 提供的原生移动伴侣：iOS（SwiftUI）与 Android（Jetpack Compose）客户端加本地 Go 网关 mgy，通过 ConnectRPC 协议连接电脑上运行的 Antigravity。支持实时流式对话、高危命令审批（灵动岛/锁屏/锁屏实时活动/APNs 推送）、多智能体工作流看板、5h/7d 配额监控，远程链路使用 E2EE 加密。客户端上架 App Store 与 GitHub Releases，网关提供脚本、Homebrew 与 PowerShell 安装方式。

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

- 本地 Go 网关（mgy）经官方 ConnectRPC 协议连接本机 Antigravity，不提取 OAuth 凭据
- iOS 灵动岛与锁屏实时活动审批推送，Android 支持 FCM 推送
- 5h/7d 配额监控、上下文水位拆解与 Token 历史图表
- 零知识 E2EE 加密与多地域中继池，支持自建中继/IPv6/局域网/Tailscale

## 适用场景

- 在手机上远程对话并审批电脑上 Antigravity Agent 的高危命令
- 离席时通过灵动岛/APNs 推送快速允许或拒绝执行请求
- 监控 AI 编码的配额消耗与上下文占用情况
- 在手机上查看多智能体工作流进度与代码 Diff

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L123: - **智能辅助套件（AI Assist）**：通过本机 Antigravity 原生接口无状态执行（零额外会话、跨设备同步），并支持**自定义 API Key、网关 Provider 目录与远端 `/models` 实时拉取*

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 10 --> 299
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232, 243, 256, 261, 269, 275]
```

2026-11-26 34 → 2026-12-21 275（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c0bd3870111f` · [字段定义](../../DATASET.md)*
