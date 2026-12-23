# GHSaiMo/antigravity-mobile

⭐ 298 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**给 Antigravity AI Agent 用户的原生 iOS/Android 移动伴侣应用**

Multigravity 是 Google Antigravity AI Agent 的移动与远程伴侣客户端，覆盖 iOS、Android、PWA 与桌面 Web 四端。本地 Go 网关 `mgy` 通过 ConnectRPC 连接本机 Antigravity 运行时，声明不提取 OAuth 凭据、不做 API 代理；中继路径强制 `mgy-e2ee-v1` 端到端加密。功能含实时聊天流式输出、Dynamic Island/APNs 审批通知、5h/7d 配额组件、多主机切换与二维码配对。iOS 已上架 App Store，Android 提供 APK，网关经 Homebrew 或脚本安装。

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

- 本地 Go 网关 mgy 经 ConnectRPC 直连官方 Antigravity 运行时，声明零凭据提取
- Dynamic Island、锁屏 Live Activity 与 APNs 高风险命令审批（Allow/Deny）
- 5h/7d 配额仪表、20 周令牌热力图与多账户切换
- 多主机解耦切换、二维码配对、内置离线 Demo 模式与 20 语言 UI

## 适用场景

- 在手机上远程查看和审批 Antigravity Agent 的决策与高风险命令
- 出门时通过移动端监控多台机器上 Agent 会话与配额消耗
- 在iPad 或浏览器 PWA 上续聊桌面端 Agent 的任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L9: > 🔒 **Official Local ConnectRPC Bridge · Zero Credential Extraction**: The local Go gateway talks directly to the of
> L39: ### 1. Install Desktop / Server Gateway (`mgy`)

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8 --> 324
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232, 243, 256, 261, 269, 275, 283, 298]
```

2026-11-26 34 → 2026-12-23 298（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `256964b30d7a` · [字段定义](../../DATASET.md)*
