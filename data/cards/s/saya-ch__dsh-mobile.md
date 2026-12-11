# saya-ch/dsh-mobile

⭐ 1,075 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**让手机远程使用电脑上 DeepSeek Harness 的插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件，提供独立的移动 HTTPS 入口与设备配对机制，使手机浏览器或 Android App 能继续使用电脑上的会话、工作区、消息和工具。连接支持局域网，以及 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理、托管 Caddy 和实验性 iroh 等远程通道。原生 App 正式支持 Android 10+，iOS/iPadOS 走主屏幕 Web App（PWA），另有 Windows 客户端 alpha 预览。插件不修改 DeepSeek Harness 源码，支持网页推送、任务通知、一键诊断与多设备管理。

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

- 六种远程通道加局域网，配对二维码/链接/密钥一次配对
- 独立 HTTPS 与设备配对，凭据存 Keystore，支持远程撤销设备
- iPhone/iPad 主屏幕 Web App 支持网页推送（iOS 18.4+）
- DSH 对话内用 /mobile 定制手机端界面

## 适用场景

- 在手机上继续操作电脑里的 DSH 会话和工作区
- 手机离开电脑所在网络时通过隧道远程访问
- 接收任务完成与待输入提醒的通知

## 场景标签

 · 领域:开发工具/AI agent 移动访问

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L29: > DSH Mobile 是 DeepSeek Harness 社区插件，原生 App 目前正式支持 Android；另有 **Windows 客户端（alpha 预览）**，支持 Windows 10 / 11 x64：下载安装

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 998 --> 1082
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1075]
```

2026-11-26 1,005 → 2026-12-11 1,075（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3d5f1bfc0364` · [字段定义](../../DATASET.md)*
