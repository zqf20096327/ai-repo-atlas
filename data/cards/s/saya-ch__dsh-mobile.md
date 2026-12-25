# saya-ch/dsh-mobile

⭐ 1,158 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**让手机远程安全使用电脑端 DeepSeek Harness 的插件与 App**

DSH Mobile 是 DeepSeek Harness 的社区插件，提供 Android App、Windows 客户端（alpha）与 iPhone/iPad 主屏幕 PWA 三种入口，使手机通过局域网或 Tailscale、cpolar、cloudflared、自建 FRP、iroh 等远程通道连接电脑，继续使用同一份会话、工作区、消息与工具。安全机制包括独立 HTTPS、扫码/密钥设备配对、局域网私有 CA、凭据存 Keystore、第三方 WS 默认拦截。支持触屏布局、八种语言、多设备管理、一键诊断，并可用 `/mobile` 在 DSH 对话中定制界面。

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

- 六种远程通道（Tailscale/cpolar/cloudflared/FRP/反向代理/iroh）与局域网访问
- 扫码/链接/密钥配对与多设备管理，设备可撤销授权
- iPhone/iPad 主屏幕 PWA 与网页推送（iOS 18.4+），Android 原生任务通知
- 诊断工具生成脱敏报告，DSH 对话内 `/mobile` 定制手机端

## 适用场景

- 在手机上继续操作电脑端 DeepSeek Harness 的会话与工具
- 外出时通过远程隧道安全访问家中电脑上的 DSH
- 为 iPhone 主屏幕添加可推送通知的 Web App 使用 DSH

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: > DSH Mobile 是 DeepSeek Harness 社区插件，原生 App 目前正式支持 Android；另有 **Windows 客户端（alpha 预览）**，支持 Windows 10 / 11 x64：下载安装
> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 990 --> 1173
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090, 1096, 1100, 1107, 1110, 1119, 1123, 1125, 1131, 1133, 1140, 1152, 1158]
```

2026-11-26 1,005 → 2026-12-25 1,158（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ec14d28f4cf6` · [字段定义](../../DATASET.md)*
