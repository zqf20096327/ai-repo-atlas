# saya-ch/dsh-mobile

⭐ 1,047 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**手机安全远程访问 DeepSeek Harness 的插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 通过局域网或远程通道连接电脑上的 DSH，继续使用同一份会话、工作区、消息和工具。支持扫码/链接/密钥设备配对、局域网与远程访问分别启停和授权管理，并提供触屏适配布局、iPhone/iPad 主屏幕 Web App（PWA）与网页推送。安全机制包括独立 HTTPS、私有 CA、凭据存 Keystore、第三方 WebSocket 默认拦截。原生 App 目前支持 Android，Windows 客户端为 alpha 预览；插件不修改 DeepSeek Harness 源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多种远程通道：Tailscale Funnel、cpolar、cloudflared、自建 FRP、反向代理、实验性 iroh
- 独立 HTTPS 与设备配对，凭据存 Keystore，第三方 WS 默认拦截
- iPhone/iPad 主屏幕 Web App 与网页推送（iOS 18.4+）
- 在 DSH 对话中用 /mobile 定制手机端布局与功能

## 适用场景

- 在手机上继续电脑端的 DSH 会话和工具操作
- 手机离开电脑网络后通过远程通道访问
- 用 iPhone/iPad 以 PWA 方式使用而无需原生 App
- 多台电脑的集中配对与设备管理

## 场景标签

 · 领域:AI 工具配套/远程访问

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L29: > DSH Mobile 是 DeepSeek Harness 社区插件，原生 App 目前正式支持 Android；另有 **Windows 客户端（alpha 预览）**，支持 Windows 10 / 11 x64：下载安装

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1001 --> 1051
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047]
```

2026-11-26 1,005 → 2026-12-04 1,047（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ed951fe127a6` · [字段定义](../../DATASET.md)*
