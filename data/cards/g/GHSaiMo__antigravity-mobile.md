# GHSaiMo/antigravity-mobile

⭐ 316 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的开源 iOS/Android 移动与远程伴侣**

为 Google Antigravity AI Agent 提供移动端与远程访问的伴侣应用：本机 Go 网关 `mgy` 通过本地 ConnectRPC 对接官方 Antigravity 运行时，经 mgy-e2ee-v1 端到端加密中继连接手机客户端，支持实时聊天、高风险命令审批、多 Agent 工作流展示、5h/周配额小组件与 Dynamic Island/锁屏一键批准。提供 App Store、Google Play、APK、PWA 多端安装，内置离线 Demo 模式；不充当 API 代理、不做账号池、不提取 OAuth token。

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

- 本地 Go 网关 mgy + 零知识 E2EE 中继，自托管远程控制
- Dynamic Island、锁屏 Live Activity 一键 Allow/Deny 审批
- 5h/每周配额小组件、20 周 token 热力图与多账号切换
- 支持 iPhone Duo 折叠屏适配、Apple Watch 独立应用与 20 语言 UI

## 适用场景

- 离开电脑时在手机上查看并批准 Agent 的高风险命令
- 远程监控 Agent 的 5h/周配额消耗与多 Agent 并行进度
- 在手表/锁屏上接收审批推送并远程回复提示词

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L10: > 🔒 **Self-Hosted E2EE Remote Control · Zero OAuth Exposure**: The local Go gateway talks directly to the official 

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13 --> 343
    line [40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232, 243, 256, 261, 269, 275, 283, 298, 304, 310, 316]
```

2026-11-27 40 → 2026-12-26 316（+276）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2a91f85f354f` · [字段定义](../../DATASET.md)*
