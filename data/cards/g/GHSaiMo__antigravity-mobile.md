# GHSaiMo/antigravity-mobile

⭐ 243 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的原生移动伴侣与管理客户端**

由本地 Go 网关（mgy）与移动端组成的远程伴侣：iOS（SwiftUI）、Android（Compose）、PWA 与桌面工作台四端接入，提供实时对话流、高危命令审批（灵动岛/锁屏/APNs 推送）、多智能体工作流看板、5h/7d 配额仪表盘、语音通话与多模态上传。网关经官方 ConnectRPC 直连本机 Antigravity，不做凭据提取；远程链路走零知识 E2EE 中继池，支持自建中继与 IPv6 直连。MIT 开源，iOS 正式版已上架 App Store。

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

- 四端原生客户端 + Go 单二进制网关，扫码配对即用
- 灵动岛/锁屏实时活动与 APNs 高危命令审批
- 5h/7d 配额仪表盘、Token 历史热力图与上下文水位拆解
- 零知识 E2EE（ECDH P-256 + AES-256-GCM）多地域中继池

## 适用场景

- 离席时在手机上审批 Agent 的高危命令与决策
- 监控配额消耗与上下文水位，及时压缩或换会话
- 远程查看多智能体工作流进度与终端日志
- 移动端审查代码 Diff 并推进方案

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L15: > 🔒 **本机官方直连 · 零凭据提取**：本地 Go 网关通过官方本地 **ConnectRPC** 协议直连你电脑上运行的正版 Antigravity，**绝不提取 Google OAuth 凭据、非第三方 API 转发、不
> L171: |**本地网关 (`mgy`)**|Go 单一二进制 (`cmd/gateway` / `internal/`)|实例自愈发现、E2EE 中继/WS/ConnectRPC 代理、FTS5 检索、配额与通知引擎|

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 14 --> 263
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232, 243]
```

2026-11-26 34 → 2026-12-17 243（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b64ce7df7c94` · [字段定义](../../DATASET.md)*
