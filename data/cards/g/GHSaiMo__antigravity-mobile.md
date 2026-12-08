# GHSaiMo/antigravity-mobile

⭐ 154 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的原生 iOS/Android 移动伴侣客户端**

为桌面端 Google Antigravity AI Agent 提供移动伴侣客户端与本地 Go 网关（mgy）：手机端实时对话、审批高危命令、调度多智能体工作流，并展示上下文水位与 5h/7d 配额。网关经官方本地 ConnectRPC 直连本机 Antigravity，远程链路强制零知识端到端加密；支持 APNs/灵动岛审批推送、多账号额度切换与离线演示模式。提供 iOS App Store/TestFlight 安装包、Android APK、浏览器 PWA/桌面工作台与脚本安装的网关。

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

- 本地 Go 网关 mgy 经官方 ConnectRPC 直连本机 Antigravity，零凭据提取
- 远程链路强制 mgy-e2ee-v1 零知识端到端加密与多地域中继池
- iOS 灵动岛/锁屏实时活动一键审批，Android/APNs/FCM 推送
- 5h/7d 配额小组件、Token 历史热力图与多账号热切换

## 适用场景

- 离开电脑时在手机上审批 Agent 的高危命令与决策
- 远程查看和调度多智能体工作流与终端日志
- 监控 Antigravity 的上下文占用与配额消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L11: > 🔒 **本机官方直连 · 零凭据提取**：本地 Go 网关通过官方本地 **ConnectRPC** 协议直连你电脑上运行的正版 Antigravity，**绝不提取 Google OAuth 凭据、非第三方 API 转发**
> L163: |**本地网关 (`mgy`)**|Go 单一二进制 (`cmd/gateway` / `internal/`)|实例自愈发现、E2EE 中继/WS/ConnectRPC 代理、FTS5 检索、配额与通知引擎|

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 26 --> 127
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 119]
```

2026-11-26 34 → 2026-12-08 119（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f92831b03022` · [字段定义](../../DATASET.md)*
