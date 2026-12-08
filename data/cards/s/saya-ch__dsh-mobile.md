# saya-ch/dsh-mobile

⭐ 1,065 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**在手机上安全使用电脑端 DeepSeek Harness 的插件与 App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 通过局域网或多种远程通道（Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理、实验性 iroh、托管 Caddy）访问电脑上的 DSH 会话、工作区、消息和工具。采用独立 HTTPS 与设备配对授权机制，局域网固定私有 CA，凭据存 Keystore；支持扫码/链接配对、设备管理与一键诊断。提供 Android App、Windows 客户端（alpha）与 iOS 主屏幕 Web App 三种客户端形态，插件不修改 DSH 源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持局域网与六种远程通道，电脑端分别启停与管理配对授权
- 独立 HTTPS 与设备配对机制，局域网固定私有 CA，凭据存 Keystore
- iOS/iPadOS 主屏幕 Web App 与网页推送（六类提醒，锁屏可接收）
- 可在 DSH 对话中用 /mobile 定制手机端布局与功能

## 适用场景

- 在手机上继续操作电脑端的 DSH 会话与工作区
- 离开电脑所在网络时经远程通道访问 DSH
- iPhone/iPad 上以主屏幕 Web App 方式使用并接收任务提醒

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L84: - **移动访问 skill**：可选文档组件向 agent 提供六种远程通道与局域网各自的配置字段、状态位置、错误码含义和管理接口，使配置和排障可在对话中完成。说明。

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 999 --> 1071
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1065]
```

2026-11-26 1,005 → 2026-12-08 1,065（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `72e32c8e72d7` · [字段定义](../../DATASET.md)*
