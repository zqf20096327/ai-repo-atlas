# qunqin24/Pulse

⭐ 691 · Swift · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/qunqin24/Pulse) · [官网](https://github.com/qunqin24/Pulse/releases/latest) · 个人维护 · 中文 README

**给 macOS 用户的 AI 编码工具用量监控：屏幕边缘一眼看余量**

开源的 macOS 菜单栏/屏幕边缘浮条应用，读取本机已登录的 AI 编码服务凭据，显示 84 个服务（Claude Code、Codex、GitHub Copilot、Kimi Code 等）各自上报的用量与重置时间，支持用量预测、按天/模型/agent 的本地 token 花费统计、44 个服务商状态页与告警通知。无自有账号与服务器，密钥本地加密；支持 Swift/SwiftUI 从源码构建，发布版为 dmg 安装包，需 macOS 14+。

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

- 84 个 AI 编码服务的用量环显示，数值取自服务方自行上报
- 燃烧率预测与重置窗口时钟
- 54 个本地客户端的 token 花费统计，可按公开 API 费率折算货币
- 支持 6 种界面语言，含简体与繁体中文

## 适用场景

- 同时使用多个 AI 编码订阅，想在触发限额前看到余量
- 按天、按模型统计本机各客户端的 token 花费
- 服务商故障时收到状态页通知

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L23: - **Eighty-four services at a glance** — Claude Code, Codex, Grok Build (formerly Cursor), GitHub Copilot, Antigrav
> L96: 84 services, each read the way the product itself works — its own usage endpoint, the editor's login, a local langu
> L100: - **No Pulse account, no Pulse server** — your Mac talks to the services you use, under your own logins.

## 星数曲线

```mermaid
xychart-beta
    title "qunqin24/Pulse 星数(近 23 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 627 --> 696
    line [632, 633, 634, 635, 637, 638, 639, 641, 644, 645, 646, 654, 658, 665, 670, 672, 675, 678, 679, 681, 683, 688, 691]
```

2026-11-10 632 → 2026-12-09 691（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9ce578cb676a` · [字段定义](../../DATASET.md)*
