# saya-ch/dsh-mobile

⭐ 1,090 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**在手机上安全远程访问电脑端 DeepSeek Harness 的插件与 App**

DSH Mobile 是 DeepSeek Harness 的社区插件，配套 Android App 与 Windows 客户端（alpha），让手机浏览器或 App 通过局域网或多种远程通道连接电脑，继续使用电脑上的会话、工作区、消息和工具。连接通道覆盖 Tailscale Funnel、cpolar、cloudflared 快速/命名隧道、自建 FRP、自有反向代理、托管 Caddy 与实验性 iroh 直连。安全机制包括独立 HTTPS、扫码/链接/密钥设备配对、局域网私有 CA、凭据存 Keystore、第三方 WebSocket 默认拦截。插件不修改 DeepSeek Harness 源码，还支持在 DSH 对话中用 /mobile 指令定制手机端界面。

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

- 多通道远程访问：Tailscale/cpolar/cloudflared/FRP/反向代理/iroh（实验性）
- 扫码、链接或密钥设备配对，独立 HTTPS 与私钥 CA 机制
- 移动端专属布局、多语言界面、iPhone/iPad 主屏幕 Web App 与网页推送
- 一键诊断生成脱敏报告，可在 DSH 对话中定制手机端

## 适用场景

- 在手机上继续操作电脑端 DSH 的会话与工具
- 离开电脑所在网络时通过远程通道访问
- iPhone/iPad 添加主屏幕 Web App 并接收网页推送通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L77: - **在手机上继续电脑端的工作**：同一份会话、工作区、消息和工具，实时同步。

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 997 --> 1098
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090]
```

2026-11-26 1,005 → 2026-12-13 1,090（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `de98e0fa14fa` · [字段定义](../../DATASET.md)*
