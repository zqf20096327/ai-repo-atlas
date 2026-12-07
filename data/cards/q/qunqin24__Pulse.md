# qunqin24/Pulse

⭐ 688 · Swift · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/qunqin24/Pulse) · [官网](https://github.com/qunqin24/Pulse/releases/latest) · 个人维护 · 中文 README

**给 macOS 开发者在屏幕边缘显示 84 个 AI 编码工具用量余量的监视器**

一款免费开源的原生 macOS 应用（Swift/SwiftUI，Apache 2.0），常驻屏幕边缘或菜单栏，用环形指示器展示 84 个 AI 编码服务的用量限额与重置时间。不设自有账号或服务器，直接复用用户已有登录凭据读取各服务自身上报的用量数据，并按用量变色、提供燃尽率预测、用量通知、token 花费统计（54 个本地客户端按公开 API 价格折算）、44 个服务商状态页监测及 `Pulse --json` 脚本接口。支持六种语言界面，密钥在本机加密存储。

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

- 84 个 AI 编码服务的用量环形指示器，含每账户限额与重置时间
- 无自有账号/服务器，凭据与用量记录仅存本机并加密
- 燃尽率预测、限额通知与 44 个服务商状态页故障提醒
- token 花费统计按公开 API 价格折算，支持多币种与分享式用量总结卡片

## 适用场景

- 同时使用 Claude Code、Codex、Cursor 等多个 AI 编码工具时集中查看剩余额度
- 避免使用中突然触发限速
- 按日/模型/Agent 统计本地客户端的 token 花费

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L5:  Know how much Claude Code, Codex and Cursor you have left — without opening a single usage page.
> L24: - **No Pulse account, no Pulse server** — it uses the logins you already have, and nothing is sent back.
> L96: 84 services, each read the way the product itself works — its own usage endpoint, the editor's login, a local langu

## 星数曲线

```mermaid
xychart-beta
    title "qunqin24/Pulse 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 586 --> 697
    line [595, 630, 632, 633, 634, 635, 637, 638, 639, 641, 644, 645, 646, 654, 658, 665, 670, 672, 675, 678, 679, 681, 683, 688]
```

2026-11-07 595 → 2026-12-07 688（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fe7b53b72001` · [字段定义](../../DATASET.md)*
