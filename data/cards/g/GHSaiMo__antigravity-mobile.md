# GHSaiMo/antigravity-mobile

⭐ 96 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity 智能体的开源原生移动端伴侣**

为 Google Antigravity AI Agent 提供的 MIT 开源移动伴侣，含 iOS（SwiftUI）、Android（Compose）、PWA 四端客户端与本地 Go 网关 mgy。用户在手机上实时对话、审批高危命令、调度多智能体工作流、查看上下文水位与 5h/7d 配额。机制上手机仅与本地 mgy 网关通信，不直连 Google 后端，公网中继路径强制端到端加密；iOS 上架 App Store 与 TestFlight，Android 从 Releases 下载 APK。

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

- iOS 灵动岛与锁屏实时活动联动的高危命令审批
- 本地 Go 单二进制网关 mgy，扫码配对并内置 Cloudflare Tunnel 域名
- 零知识 E2EE v2 中继池与多链路自动择优
- 5h/7d 配额仪表盘、Token 历史热力图与阈值自动切号

## 适用场景

- 在手机上远程审批电脑上 Antigravity 智能体的高危操作
- 离席时通过灵动岛/锁屏实时追踪智能体任务进度
- 监控多账号 Claude/Gemini 配额消耗并自动切换账号

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L139: 手机端 (iOS / Android / PWA) ──[LAN / Tailscale / Zero-Knowledge E2EE Relay / Cloudflare HTTPS]──▶ mgy Go 网关 ──▶ Anti
> L200:  Multigravity 是专注**手机与跨端远程操控**的原生移动伴侣（命令行工具为 `mgy`），与桌面多开脚本无关，也**不是**第三方 AI 套壳或 API 代理。所有模型调用、Skills、MCP 工具与 `/swa

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 28 --> 102
    line [34, 40, 47, 53, 55, 59, 73, 85, 96]
```

2026-11-26 34 → 2026-12-05 96（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d2b935b27d3b` · [字段定义](../../DATASET.md)*
