# affromero/flight-finder

⭐ 203 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/affromero/flight-finder) · [官网](https://flight-finder.org) · 个人维护

**自托管的机票酒店租车价格追踪应用，带提醒与历史**

自托管应用，可独立追踪机票、酒店与租车三类价格，提供 Web、CLI、桌面启动器与 PWA 多种界面。核心机制：以无头 Chromium 抓取 Google Hotels、Booking.com、DiscoverCars、Auto Europe 等来源，记录价格历史并触发目标价/新低提醒（Pushover、Telegram 等通知渠道）。自然语言请求需自备 AI provider（BYOK，声明可 100% 本地），结构化表单搜索不依赖 AI；未验证价格不能触发提醒，预订仍在供应商处完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web、CLI、桌面启动器与 PWA 手机访问四种界面
- BYOK：自备 AI provider，声明可 100% 本地运行 LLM
- 酒店与租车结构化表单搜索无需 AI；自然语言请求生成可审阅草稿
- MCP 接口 /api/mcp，可连接 Hermes 等 MCP 客户端管理追踪器

## 适用场景

- 追踪某条航线的机票价格并在降价时收到提醒
- 自托管记录酒店与租车的价格历史并设目标价
- 在终端用自然语言搜索 NYC 到 Tokyo 7 月低于 $800 的机票
- 通过 MCP 客户端查询和变更已有价格追踪器

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Track flights, hotels, and car rentals independently in one self-hosted app.
> L68:  alert and inspect the recorded history. The structured hotel form does not use AI.
> L166: The structured form works without AI. An optional natural-language request

## 星数曲线

```mermaid
xychart-beta
    title "affromero/flight-finder 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 194 --> 204
    line [195, 196, 197, 198, 199, 200, 201, 202, 203, 203]
```

2026-12-04 195 → 2027-01-02 203（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a7f923f32366` · [字段定义](../../DATASET.md)*
