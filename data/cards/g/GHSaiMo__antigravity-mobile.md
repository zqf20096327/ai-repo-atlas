# GHSaiMo/antigravity-mobile

⭐ 107 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的开源 iOS/Android 移动伴侣**

为桌面端 Google Antigravity AI Agent 提供移动与远程伴侣层：本地 Go 网关 `mgy` 经官方 ConnectRPC 直连本机 Antigravity，移动端（SwiftUI iOS / Jetpack Compose Android / PWA / 桌面工作台）提供实时对话、高危命令审批、多智能体工作流看板、5h/7d 配额仪表盘与灵动岛/锁屏实时活动。远程链路走 `mgy-e2ee-v1` 端到端加密中继池，声明不提取 OAuth 凭据。提供 App Store / TestFlight / APK 安装包及安装脚本，MIT 许可。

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

- 本地 Go 网关 `mgy` 经 ConnectRPC 直连本机 Antigravity，声明零凭据提取
- 灵动岛/锁屏实时审批与 5h/7d 配额小组件（iOS APNs、Android FCM）
- 多智能体工作流蜂巢看板、并发 Sub-Agents 状态与 Diff 审查
- 零知识 E2EE v2 中继池，支持自建中继、IPv6 直连、局域网与 Tailscale

## 适用场景

- 离开电脑时用手机审批 Agent 的高危命令与方案放行
- 远程监控多账号配额消耗与上下文水位
- 在手机上调度和查看多智能体并行工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L11: > 🔒 **本机官方直连 · 零凭据提取**：本地 Go 网关通过官方本地 **ConnectRPC** 协议直连你电脑上运行的正版 Antigravity，**绝不提取 Google OAuth 凭据、非第三方 API 转发**
> L161: |**本地网关 (`mgy`)**|Go 单一二进制 (`cmd/gateway` / `internal/`)|实例自愈发现、E2EE 中继/WS/ConnectRPC 代理、FTS5 检索、配额与通知引擎|

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 27 --> 114
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107]
```

2026-11-26 34 → 2026-12-06 107（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2d64baf284f5` · [字段定义](../../DATASET.md)*
