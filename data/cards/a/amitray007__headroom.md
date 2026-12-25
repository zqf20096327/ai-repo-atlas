# amitray007/headroom

⭐ 91 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/amitray007/headroom) · [官网](https://headroom.theblank.club) · 个人维护

**自托管仪表盘：汇总你付费的各 AI 订阅额度与花费**

自托管的 Web 仪表盘，聚合多个 AI 订阅账号的额度、重置时间、信用余额与花费：每个账号一个面板，按接近上限排序、在时间线上展示重置窗口、用统一货币汇总钱包支出，并提供用量分析与阈值告警（应用内通知、Telegram、webhook）。通过各服务商官方 CLI 一次性登录后由后台定时刷新，凭据以 AES-256-GCM 加密存储，默认只读、不发模型请求。仅支持自托管，无云版本。README 提醒读取私有接口可能导致账号被服务商限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude、Codex、Cursor、Copilot、Grok、Antigravity、Vercel AI Gateway 七个服务商，每家可挂多账号
- Compare 功能按剩余额度对同服务商账号排序并推荐下一个该用的账号
- 额度告警渠道：应用内通知、Telegram、签名 webhook，可设自定义花费预算
- 只读 MCP 服务器，让 Claude Code、Codex、Cursor 等 agent 查询额度

## 适用场景

- 同时付费多个 AI 订阅，想在一张页面上看剩余额度与重置时间
- 在同一服务商下管理多个账号并决定下一个该用哪个
- 统一追踪各 AI 订阅的月度花费与续费
- 额度快用完时通过 Telegram 或 webhook 及时收到提醒

## 场景标签

 · 领域:开发者工具/账号与额度管理

## 证据(README 行号)

> L7: Self-hosted dashboard for Claude, Codex, Cursor, Copilot, Grok, Antigravity and Vercel AI Gateway.
> L31: Headroom signs in to each account once, refreshes them in the background, and shows everything on one page: what is
> L94: - Read only by default. Monitoring never sends a model request, redeems a reset or buys credits. Using a banked Cod

## 星数曲线

```mermaid
xychart-beta
    title "amitray007/headroom 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-07", "2026-12-23", "2026-12-25"]
    y-axis "stars" 85 --> 92
    line [86, 87, 88, 90, 91, 91]
```

2026-11-26 86 → 2026-12-25 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `1cf7336e72d3` · [字段定义](../../DATASET.md)*
