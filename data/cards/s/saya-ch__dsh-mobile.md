# saya-ch/dsh-mobile

⭐ 1,119 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**手机远程使用电脑端 DeepSeek Harness 的插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 通过局域网或多种远程通道（Tailscale Funnel、cpolar、cloudflared、自建 FRP、反向代理、实验性 iroh）连接电脑，继续使用电脑上的会话、工作区、消息和工具。提供移动端触屏布局、扫码/链接/密钥配对与设备管理、独立 HTTPS 与私有 CA 安全机制、iOS 主屏幕 PWA 与网页推送、`/mobile` 对话定制界面。插件不修改 DeepSeek Harness 源码；正式支持 Android 10+，另有 Windows 客户端 alpha 预览。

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

- 六种远程通道加局域网连接，含实验性 iroh 加密直连与中继
- 扫码/链接/密钥配对与多设备管理，凭据存 Keystore
- iPhone/iPad 主屏幕 Web App（PWA）与六类网页推送
- 在 DSH 对话中用 `/mobile` 定制手机端布局与功能

## 适用场景

- 在手机上继续电脑端的 DeepSeek Harness 会话和工具
- 离开电脑所在网络时经远程通道安全访问
- iPhone 上免安装地以 PWA 方式使用并接收推送
- 在对话中完成远程通道的配置与排障

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L77: - **在手机上继续电脑端的工作**：同一份会话、工作区、消息和工具，实时同步。

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 994 --> 1130
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090, 1096, 1100, 1107, 1110, 1119]
```

2026-11-26 1,005 → 2026-12-18 1,119（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `540fd751a7c3` · [字段定义](../../DATASET.md)*
