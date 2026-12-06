# saya-ch/dsh-mobile

⭐ 1,060 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**手机远程使用电脑 DeepSeek Harness 的插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 通过局域网访问电脑上的 DSH 会话、工作区、消息和工具；远程访问可选 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理及实验性 iroh 直连。提供移动触屏布局、扫码/链接/密钥设备配对、iOS/iPadOS 主屏幕 PWA 与网页推送、一键诊断报告，以及对话中用 `/mobile` 定制手机端。插件不修改 DeepSeek Harness 源码；Windows 客户端为 alpha 预览，iroh 不支持手机浏览器。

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

- 局域网与六类远程通道接入，含实验性 iroh 加密直连
- 扫码/链接/密钥配对，电脑端可查看和撤销设备授权
- iPhone/iPad 主屏幕 PWA 与网页推送（iOS 18.4+）
- 对话内用 `/mobile <需求>` 定制手机端界面

## 适用场景

- 在手机上继续操作电脑端的 DSH 会话和工具
- 离开电脑所在网络后经隧道远程访问
- iPhone 用户以 PWA 方式免安装使用并接收推送通知

## 场景标签

 · 领域:开发者工具/远程访问

## 证据(README 行号)

> L29: > DSH Mobile 是 DeepSeek Harness 社区插件，原生 App 目前正式支持 Android；另有 **Windows 客户端（alpha 预览）**，支持 Windows 10 / 11 x64：下载安装
> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L71: - **多种远程通道**：Tailscale、cpolar、cloudflared 快速/命名隧道、自建 FRP、自有反向代理，以及无需域名和公网端口的实验性 iroh；Windows/Linux x64 还可由插件托管 Cadd

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1000 --> 1065
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060]
```

2026-11-26 1,005 → 2026-12-06 1,060（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7419fc22aa53` · [字段定义](../../DATASET.md)*
