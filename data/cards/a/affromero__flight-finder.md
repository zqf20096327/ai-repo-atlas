# affromero/flight-finder

⭐ 202 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/affromero/flight-finder) · [官网](https://flight-finder.org) · 个人维护

**自托管机票/酒店/租车价格追踪器，支持降价提醒与历史曲线**

自托管应用，聚合航班、酒店（Google Hotels/Booking.com）、租车（DiscoverCars/Auto Europe）三类价格追踪：结构化表单搜索、价格历史图表、目标价与新低提醒（Pushover 等通知渠道）、多用户家庭成员权限。AI 为可选能力：自带 API key 的自然语言请求生成草稿供确认，CLI 可通过 Claude Code/Codex 订阅执行搜索；酒店结构化表单不使用 AI。无头 Chromium 抓取，提供安装脚本、Docker 部署与桌面启动器（macOS/Windows/Linux），支持 PWA 手机访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 航班/酒店/租车三类独立价格追踪与历史记录
- Pushover 提醒渠道与目标价、新低告警
- BYOK 自然语言搜索生成草稿，结构化表单可完全不用 AI
- 安装脚本一键部署，桌面启动器可一键拉起 Docker 栈，CLI 支持无头 VPS

## 适用场景

- 长期盯着某条航线或租车报价，降价时收到推送
- 家庭多人各自管理自己的旅行追踪器
- 在无 GUI 的 VPS 上通过 SSH 跑价格监控并在手机查看

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Track flights, hotels, and car rentals independently in one self-hosted app.
> L68:  alert and inspect the recorded history. The structured hotel form does not use AI.
> L154: The structured form works without AI. An optional natural-language request

## 星数曲线

```mermaid
xychart-beta
    title "affromero/flight-finder 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-27", "2026-12-29"]
    y-axis "stars" 192 --> 203
    line [193, 194, 195, 196, 197, 198, 199, 200, 201, 202, 202]
```

2026-11-30 193 → 2026-12-29 202（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `7562695cff13` · [字段定义](../../DATASET.md)*
