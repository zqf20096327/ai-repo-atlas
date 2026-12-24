# saya-ch/dsh-mobile

⭐ 1,152 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**手机远程使用电脑上 DeepSeek Harness 的插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 经局域网或多种远程通道（Tailscale Funnel、cpolar、cloudflared、自建 FRP、反向代理、实验性 iroh）连接电脑，继续使用电脑端的会话、工作区、消息和工具。安全机制包括独立 HTTPS、扫码/密钥设备配对、私有 CA、凭据存 Keystore。提供移动端布局、多设备管理、连接诊断、网页推送，并可在 DSH 对话中用 /mobile 定制手机端。插件不修改 DeepSeek Harness 源码。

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

- 多种远程通道：Tailscale、cpolar、cloudflared、FRP、反向代理与实验性 iroh 加密直连
- 扫码/链接/密钥配对与多设备集中管理，可远程撤销授权
- 独立 HTTPS 与私有 CA 的安全设计，第三方 WS 默认拦截
- 在 DSH 对话中用 /mobile 按需求定制手机端

## 适用场景

- 在手机上继续电脑端 DSH 的会话和工作区
- 离开电脑所在网络时经远程隧道访问
- 为 iPhone/iPad 添加主屏幕 Web App 并接收网页推送

## 场景标签

 · 领域:开发工具/AI Agent 移动接入

## 证据(README 行号)

> L29: > DSH Mobile 是 DeepSeek Harness 社区插件，原生 App 目前正式支持 Android；另有 **Windows 客户端（alpha 预览）**，支持 Windows 10 / 11 x64：下载安装
> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 991 --> 1166
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090, 1096, 1100, 1107, 1110, 1119, 1123, 1125, 1131, 1133, 1140, 1152]
```

2026-11-26 1,005 → 2026-12-24 1,152（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d7d462b42f1b` · [字段定义](../../DATASET.md)*
