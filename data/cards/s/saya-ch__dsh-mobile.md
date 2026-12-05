# saya-ch/dsh-mobile

⭐ 1,052 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/saya-ch/dsh-mobile) · 个人维护 · 中文 README

**手机远程使用电脑端 DeepSeek Harness 的插件与 Android App**

DSH Mobile 是 DeepSeek Harness 的社区插件：插件运行在电脑上，手机经局域网或 Tailscale Funnel、cpolar、cloudflared、自建 FRP、反向代理、实验性 iroh 等远程通道连接，继续使用电脑上的会话、工作区、消息和工具。提供移动端触屏布局、扫码/密钥配对与设备管理、独立 HTTPS 证书与 Keystore 凭据存储、网页推送与任务通知，并支持在 DSH 对话里用 /mobile 定制手机端。原生 App 支持 Android 10+，iOS/iPadOS 走主屏幕 PWA，另有 Windows 客户端（alpha）。插件不修改 DeepSeek Harness 源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种远程通道加局域网，通道选择指南与一键诊断报告
- 扫码/链接/密钥配对，设备列表统一管理、可撤销授权
- iPhone/iPad 主屏 PWA 网页推送（iOS 18.4+），Android 原生任务通知
- 移动访问 skill：六种通道的配置字段与错误码供 agent 在对话中排障

## 适用场景

- 离开电脑时用手机继续 DSH 上的会话和工作区
- 在 Android App 中统一查看和管理多台已配对电脑
- 无域名和公网入口时用 iroh 实现手机直连电脑
- iPhone 锁屏后接收 DSH 任务完成与待输入提醒

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L49: DSH Mobile 是一个 DeepSeek Harness 插件，让手机浏览器或 Android App 通过局域网，或可选的 Tailscale Funnel、cpolar、cloudflared、自建 FRP、自有反向代理
> L88: 在应用的 **插件** 页面安装并启用 `dsh-mobile`，再打开 **移动访问** 配置局域网或远程通道。安装请走插件管理器或 `npm install dsh-mobile`，不必指定版本号：仓库顶部写的正式版本发布时间
> L154: > 该客户端仍是 **alpha 预览**（当前 `0.1.5-alpha`），以预发布形式单独发布，不随插件发布，也不在 npm 包里；插件与 Android App 才是稳定面。它尚未在真实 Windows 机器上完成验收，

## 星数曲线

```mermaid
xychart-beta
    title "saya-ch/dsh-mobile 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1001 --> 1056
    line [1005, 1010, 1015, 1017, 1021, 1029, 1039, 1047, 1052]
```

2026-11-26 1,005 → 2026-12-05 1,052（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cf68b04da7fd` · [字段定义](../../DATASET.md)*
