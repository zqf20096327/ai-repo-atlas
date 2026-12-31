# saya-ch/dsh-mobile

⭐ 1,192 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/saya-ch/dsh-mobile) · [官网](https://dsh-mobile.saya.work/) · 个人维护 · 中文 README

**在手机上远程使用电脑端 DeepSeek Harness 的插件与 App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 通过局域网或多种远程通道访问电脑上的 DSH，沿用同一份会话、工作区、消息与工具。通道包括 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理与 iroh 加密直连；支持扫码/链接配对、独立 HTTPS、设备信任管理与网页推送。插件不修改 DSH 源码，通过插件管理器或 npm 安装；iOS 无原生 App，以 Safari 主屏幕 PWA 方式使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持局域网及 Tailscale、cpolar、cloudflared、FRP、反向代理、iroh 等多通道连接
- 扫码/链接/密钥配对与电脑端设备授权撤销管理
- iPhone/iPad 以 PWA 方式使用并支持网页推送（iOS 18.4+）
- 在 DSH 对话中以 /mobile 指令定制手机端界面

## 适用场景

- 在手机上继续操作电脑端的 DeepSeek Harness 会话与工具
- 离开电脑所在网络时经远程通道继续访问
- 为 iPhone/iPad 添加主屏幕 Web App 并接收推送提醒
- 多台电脑统一在 App 设备列表中管理与切换

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: 用手机使用电脑中的 DeepSeek Harness
> L47: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1004 --> 1209
    line [1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090, 1096, 1100, 1107, 1110, 1119, 1123, 1125, 1131, 1133, 1140, 1152, 1158, 1164, 1168, 1174, 1192]
```

2026-12-01 1,021 → 2026-12-31 1,192（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f3bc515c08af` · [字段定义](../../DATASET.md)*
