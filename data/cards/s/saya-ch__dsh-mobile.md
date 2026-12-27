# saya-ch/dsh-mobile

⭐ 1,168 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/saya-ch/dsh-mobile) · [官网](https://dsh-mobile.saya.work/) · 个人维护 · 中文 README

**手机远程使用电脑 DeepSeek Harness 的插件与 App**

DSH Mobile 是 DeepSeek Harness 的社区插件，配套 Android App 与 Windows 客户端（alpha 预览），让手机浏览器或 App 通过局域网或远程通道连接电脑，继续使用电脑端的会话、工作区、消息和工具。支持 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理与 iroh 六种远程通道，以及 iPhone/iPad 主屏幕 Web App 与网页推送。安全上采用独立 HTTPS 与设备配对、私有 CA、凭据存 Keystore；插件不修改 DeepSeek Harness 源码。Windows 客户端以预发布形式单独发布。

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

- 局域网与 6 种远程通道：Tailscale、cpolar、cloudflared、FRP、反向代理、iroh 加密直连
- iPhone/iPad 主屏幕 Web App（PWA）网页推送，页面关闭或锁屏后可接收
- 扫码/链接/密钥一次配对，多设备管理、一键诊断与脱敏报告
- 在 DSH 对话中用 /mobile <需求> 定制手机端

## 适用场景

- 离开电脑时用手机继续 DSH 上的会话与任务
- 多台电脑统一在 App 设备列表中管理配对
- iPhone 无原生 App 时用 PWA 接收任务提醒
- 排查远程连接不通时生成诊断报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L47: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L84: - **移动访问 skill**：可选文档组件向 agent 提供六种远程通道与局域网各自的配置字段、状态位置、错误码含义和管理接口，使配置和排障可在对话中完成。说明。

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1000 --> 1183
    line [1015, 1017, 1021, 1029, 1039, 1047, 1052, 1060, 1065, 1069, 1075, 1085, 1090, 1096, 1100, 1107, 1110, 1119, 1123, 1125, 1131, 1133, 1140, 1152, 1158, 1164, 1168]
```

2026-11-28 1,015 → 2026-12-27 1,168（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3a75d0011f07` · [字段定义](../../DATASET.md)*
