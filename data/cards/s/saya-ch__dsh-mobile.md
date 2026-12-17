# saya-ch/dsh-mobile

⭐ 1,110 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**给开发者在手机上远程使用电脑端 DeepSeek Harness 的插件与 App**

DSH Mobile 是 DeepSeek Harness 的社区插件，配套 Android App 与 Windows alpha 客户端，让手机浏览器或原生 App 通过局域网或远程通道访问电脑上的 DSH，继续使用同一份会话、工作区、消息与工具。提供触屏移动布局、扫码配对与多设备管理、独立 HTTPS 与设备信任机制、诊断报告生成，以及 iPhone/iPad 主屏 Web App 与网页推送。远程通道可选 Tailscale Funnel、cpolar、cloudflared、自建 FRP、反向代理与实验性 iroh。插件不修改 DeepSeek Harness 源码。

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

- 局域网与六种远程通道连接，手机无需额外安装隧道客户端
- 扫码/链接/密钥配对，独立 HTTPS 与设备授权撤销机制
- iPhone/iPad 主屏 Web App 与网页推送（iOS 18.4+）
- 在 DSH 对话中用 /mobile 定制手机端界面

## 适用场景

- 在同一 Wi-Fi 下用手机继续电脑上的 DSH 会话
- 离开电脑所在网络后经远程通道访问电脑端
- 为 iPhone/iPad 添加主屏 Web App 并接收任务通知

## 场景标签

 · 领域:开发工具/远程访问

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L77: - **在手机上继续电脑端的工作**：同一份会话、工作区、消息和工具，实时同步。

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 995 --> 1120
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090, 1096, 1100, 1107, 1110]
```

2026-11-26 1,005 → 2026-12-17 1,110（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `523534d5a486` · [字段定义](../../DATASET.md)*
