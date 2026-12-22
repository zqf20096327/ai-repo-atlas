# saya-ch/dsh-mobile

⭐ 1,133 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的手机远程访问插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 通过局域网及 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理、实验性 iroh 等远程通道连接电脑，延续使用电脑上的会话、工作区、消息与工具。提供独立 HTTPS 与扫码/密钥配对、设备管理、移动界面适配、iPhone/iPad 主屏幕 Web App 与网页推送、任务通知、诊断报告，并支持在 DSH 对话里用 `/mobile` 定制手机端。插件不修改 DeepSeek Harness 源码。Windows 另有 alpha 预览客户端。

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

- 多种远程通道：Tailscale、cpolar、cloudflared、自建 FRP、反向代理、实验性 iroh
- 独立 HTTPS 与设备配对，局域网固定私有 CA，凭据存 Keystore，第三方 WS 默认拦截
- iPhone/iPad 主屏幕 Web App 与六类网页推送，Android 独立任务通知
- 在 DSH 对话中用 `/mobile <需求>` 定制手机端，一键诊断与脱敏报告

## 适用场景

- 出门后用手机继续操作电脑上的 DSH 会话和工具
- 国内无公网环境用 cpolar/FRP/iroh 打通远程访问
- iPhone 加到主屏幕接收任务完成推送
- 多台电脑统一在 App 设备列表里配对与管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L94: 先在电脑安装插件，再用 Android App 或手机浏览器配对。按你使用的 DSH 选择安装方式。
> L84: - **移动访问 skill**：可选文档组件向 agent 提供六种远程通道与局域网各自的配置字段、状态位置、错误码含义和管理接口，使配置和排障可在对话中完成。说明。

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 993 --> 1145
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090, 1096, 1100, 1107, 1110, 1119, 1123, 1125, 1131, 1133]
```

2026-11-26 1,005 → 2026-12-22 1,133（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d4d72fc95a44` · [字段定义](../../DATASET.md)*
