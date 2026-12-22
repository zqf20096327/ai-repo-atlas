# GHSaiMo/antigravity-mobile

⭐ 283 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 个人维护 · 中文 README

**Google Antigravity AI Agent 的开源 iOS/Android 移动伴侣应用**

为 Google Antigravity AI Agent 提供移动端远程伴侣能力的开源项目（品牌 Multigravity，CLI 工具 mgy）：在本机运行本地 Go 网关，经 ConnectRPC 连接官方 Antigravity 运行时，移动端可实时查看对话流、批准高风险命令、查看 5h/7d 配额与 token 花费热力图、管理多账号与多 agent 并行工作流。中继路径使用 mgy-e2ee-v1 端到端加密，声明不提取 OAuth 凭证、不做 API 代理。iOS 提供 App Store 安装包与 TestFlight，Android 提供 APK，另有 PWA 网页端。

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

- iOS 原生 Dynamic Island 一键批准/拒绝高风险命令，配合 APNs 推送
- 本地 Go 网关 mgy 经 ConnectRPC 连接官方运行时，中继强制零知识 E2EE
- 5h/周配额仪表、20 周 token 热力图与多账号一键切换
- 支持 iPhone Duo 折叠屏双栏工作区与 20 语言界面

## 适用场景

- 离开电脑时在手机上批准或拒绝 agent 的高危命令
- 查看 Antigravity 账号的 5h/每周配额消耗与 token 花费
- 在手机上跟踪多个并行 sub-agent 的执行进度
- 通过二维码配对管理多台 headless Linux 主机上的网关

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: > **The Full-Stack Mobile & Remote Companion for Google Antigravity AI Agent.**
> L9: > 🔒 **Official Local ConnectRPC Bridge · Zero Credential Extraction**: The local Go gateway talks directly to the of
> L76: > 💡 **Prefer a GUI & system tray?** Try the community-maintained open-source desktop companion **Multigravity Deskt

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 10 --> 307
    line [34, 40, 47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232, 243, 256, 261, 269, 275, 283]
```

2026-11-26 34 → 2026-12-22 283（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `00d750d5e094` · [字段定义](../../DATASET.md)*
