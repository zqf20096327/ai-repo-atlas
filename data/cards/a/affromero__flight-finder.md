# affromero/flight-finder

⭐ 201 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/affromero/flight-finder) · [官网](https://flight-finder.org) · 个人维护

**自托管机票/酒店/租车价格追踪应用，带提醒与历史**

自托管应用，聚合追踪航班、酒店与租车三类价格，提供价格历史图表与目标价提醒。航班/酒店/租车追踪相互独立，预订仍在原服务商完成。爬取通过无头 Chromium 运行；酒店结构化表单与租车表单不依赖 AI，可选的自然语言请求生成草稿供用户确认，AI 提供商由用户自带密钥配置，声明可 100% 本地运行。提供 Web、CLI、桌面启动器与 PWA 访问方式，支持多用户与 Pushover 等通知渠道。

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

- 航班、酒店、租车三类价格追踪与价格历史记录
- 目标价与新低价提醒，支持 Pushover 等通知渠道
- 可选自然语言搜索生成草稿，结构化表单无需 AI（BYOK）
- Web/CLI/桌面启动器/PWA 多种访问方式，支持无 GUI 的 VPS 部署

## 适用场景

- 长期追踪某条航线价格并在降价时收到提醒
- 比较不同租车供应商的含费总价并设目标价
- 在自建服务器上集中管理全家的旅行价格追踪

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Track flights, hotels, and car rentals independently in one self-hosted app.
> L68:  alert and inspect the recorded history. The structured hotel form does not use AI.
> L154: The structured form works without AI. An optional natural-language request

## 星数曲线

```mermaid
xychart-beta
    title "affromero/flight-finder 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 186 --> 202
    line [187, 189, 190, 192, 193, 194, 195, 196, 197, 198, 199, 200, 201]
```

2026-11-21 187 → 2026-12-20 201（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `3aae30eb0ac9` · [字段定义](../../DATASET.md)*
