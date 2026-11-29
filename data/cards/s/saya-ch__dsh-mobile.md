# saya-ch/dsh-mobile

⭐ 1,017 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**手机安全访问电脑端 DeepSeek Harness 的插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 通过局域网或多种远程通道使用电脑上的同一份会话、工作区、消息和工具，实时同步。支持 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理与实验性 iroh 直连；提供独立 HTTPS、设备扫码配对、设备管理与撤销、一键诊断报告、触屏移动布局、iPhone/iPad 主屏幕 Web App 与网页推送。插件不修改 DeepSeek Harness 源码，通过 npm 或插件管理器安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 局域网与多远程通道接入：Tailscale/cpolar/cloudflared/FRP/iroh 等
- 独立 HTTPS、设备配对、凭据存 Keystore、第三方 WS 默认拦截的安全机制
- iPhone/iPad 主屏幕 Web App（PWA）与网页推送（iOS 18.4+）
- 在 DSH 对话中用 /mobile <需求> 定制手机端界面

## 适用场景

- 在手机上继续电脑端 DSH 会话与工作区操作
- 离开家庭网络时通过远程隧道安全访问电脑
- 用 iPhone/iPad 以 PWA 方式接收任务完成通知

## 场景标签

 · 领域:开发者工具/远程访问

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L61: - **多种远程通道**：Tailscale、cpolar、cloudflared 快速/命名隧道、自建 FRP、自有反向代理，以及无需域名和公网端口的实验性 iroh；Windows/Linux x64 还可由插件托管 Cadd

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 1004 --> 1018
    line [1005, 1010, 1015, 1017]
```

2026-11-26 1,005 → 2026-11-29 1,017（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8618862e7dd8` · [字段定义](../../DATASET.md)*
