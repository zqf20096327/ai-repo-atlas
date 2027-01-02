# saya-ch/dsh-mobile

⭐ 1,198 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/saya-ch/dsh-mobile) · [官网](https://dsh-mobile.saya.work/) · 个人维护 · 中文 README

**用手机远程使用电脑上 DeepSeek Harness 的插件与客户端**

DeepSeek Harness 的社区插件，让手机浏览器、Android App 或 Windows 客户端通过局域网或多种远程通道连接电脑，继续使用电脑上的会话、工作区、消息和工具。支持局域网私钥 CA、Tailscale Funnel、cpolar、cloudflared、自建 FRP、iroh 加密直连等通道，提供扫码/链接配对、设备管理与撤销、诊断报告，以及 iPhone/iPad PWA 网页推送。插件不修改 DeepSeek Harness 源码。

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

- 7 种远程通道：Tailscale、cpolar、cloudflared、FRP、反向代理、托管 Caddy、iroh
- 扫码/链接/密钥配对与多设备管理，设备可从电脑端撤销
- iPhone/iPad 主屏幕 PWA 网页推送，锁屏后可接收六类提醒
- 可在 DSH 对话中用 /mobile 命令定制手机端界面

## 适用场景

- 在同一 Wi-Fi 下用手机继续电脑上的 DSH 会话
- 外出时通过远程隧道访问家里电脑的编码 agent
- iPhone 上免安装添加主屏幕 Web App 并接收任务通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L47: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L91: - **多种远程通道**：Tailscale、cpolar、cloudflared 快速/命名隧道、自建 FRP、自有反向代理，以及无需域名和公网端口的 iroh；Windows/Linux x64 还可由插件托管 Caddy H

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1024 --> 1209
    line [1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090, 1096, 1100, 1107, 1110, 1119, 1123, 1125, 1131, 1133, 1140, 1152, 1158, 1164, 1168, 1174, 1192, 1194, 1194]
```

2026-12-03 1,039 → 2027-01-02 1,194（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `860a4fc8f442` · [字段定义](../../DATASET.md)*
