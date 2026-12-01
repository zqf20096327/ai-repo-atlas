# saya-ch/dsh-mobile

⭐ 1,021 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**手机远程使用电脑端 DeepSeek Harness 的插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件，让手机浏览器或 Android App 通过局域网或多种远程通道访问电脑上的 DSH，继续使用同一份会话、工作区、消息和工具。连接方式覆盖局域网 HTTPS、Tailscale Funnel、cpolar、cloudflared、自建 FRP、反向代理及实验性 iroh 直连；移动端提供触屏布局、扫码配对、多设备管理、iPhone 主屏 PWA 网页推送与 Android 任务通知。安全上使用独立 HTTPS 与设备配对，凭据存 Keystore。插件不修改 DSH 源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 局域网与六种远程通道（Tailscale/cpolar/cloudflared/FRP/反向代理/iroh）可分别启停与授权
- 扫码、链接或密钥配对，App 统一显示并管理多台已配对电脑
- iPhone/iPad 主屏 Web App 支持网页推送，锁屏后可收提醒
- 在 DSH 对话中用 /mobile 定制手机端布局与功能

## 适用场景

- 离开电脑时用手机继续 DSH 会话与工具操作
- 在同一 Wi-Fi 下低延迟访问电脑端 agent
- iPhone 上免装原生 App 使用网页推送提醒任务完成

## 场景标签

 · 领域:开发工具/远程访问

## 证据(README 行号)

> L29: > DSH Mobile 是 DeepSeek Harness 社区插件，原生 App 目前正式支持 Android；另有 **Windows 客户端（alpha 预览）**，支持 Windows 10 / 11 x64：下载安装
> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L53: 它还能在 DSH 对话里用 `/mobile <需求>` 定制手机端。

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1004 --> 1022
    line [1005, 1010, 1015, 1017, 1021, 1021]
```

2026-11-26 1,005 → 2026-12-01 1,021（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `297ccccb6a08` · [字段定义](../../DATASET.md)*
