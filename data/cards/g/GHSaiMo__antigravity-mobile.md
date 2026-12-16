# GHSaiMo/antigravity-mobile

⭐ 243 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的开源移动伴侣与远程管控客户端**

为 Google Antigravity AI Agent 提供的移动端伴侣应用（品牌名 Multigravity）：通过本地 Go 网关 mgy 以官方 ConnectRPC 协议直连桌面端 Antigravity，用户可在 iOS/Android/PWA 上实时对话、审批高危命令、调度多智能体工作流、监控上下文水位与 5h/7d 配额。支持灵动岛/锁屏审批、APNs 推送、零知识 E2EE 中继远程接入与多账号切换。iOS 已上架 App Store，Android 提供 APK，网关为 Go 单一二进制。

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

- 本地 Go 网关 mgy 经官方 ConnectRPC 直连，零凭据提取，远程链路强制 mgy-e2ee-v1 端到端加密
- 灵动岛/锁屏实时活动与 APNs 推送审批，支持离席一键允许/拒绝高危命令
- 上下文水位拆解、Token 历史三视图与 5h/7d 配额仪表盘，支持多账号热切换
- Swarm 蜂群看板、动态多智能体工作流与 PTY 实时终端

## 适用场景

- 在手机上远程查看并审批电脑上 Antigravity Agent 的执行决策
- 离席时通过灵动岛/锁屏快捷批准或拒绝高危命令
- 实时监控 Agent 的配额消耗与上下文占用
- 移动端调度并追踪多智能体工作流进度

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L11: > 🔒 **本机官方直连 · 零凭据提取**：本地 Go 网关通过官方本地 **ConnectRPC** 协议直连你电脑上运行的正版 Antigravity，**绝不提取 Google OAuth 凭据、非第三方 API 转发**
> L159: 手机端 (iOS / Android / PWA) ──[LAN / Tailscale / Zero-Knowledge E2EE Relay / Cloudflare HTTPS]──▶ mgy Go 网关 ──▶ Anti

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 15 --> 251
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232]
```

2026-11-26 34 → 2026-12-16 232（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `86bf1c961a1e` · [字段定义](../../DATASET.md)*
