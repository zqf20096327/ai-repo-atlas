# BeterXie/ai_price_radar

⭐ 87 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/BeterXie/ai_price_radar) · [官网](https://ai.pricememo.cn/) · 个人维护 · 中文 README

**AI 订阅比价与中转站实测监控雷达，供买家与开发者查价验质**

聚合 1,055+ 公开店铺、43,500+ 条报价，覆盖 ChatGPT/Claude/Gemini/Cursor 等 AI 订阅；按品牌、官方档位、交付形态（直充/成品号/卡密）多维筛选，计算同口径可比最低价与 90 天走势。每小时对 35+ API 中转站探活，输出可用率、首字延迟与 Prompt Cache 命中率，并提供只读 REST API、静态快照流与只读 MCP Server。声明不参与交易、不代收款；技术栈 Next.js+FastAPI+PostgreSQL，Docker Compose 自托管。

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

- 聚合 1,055+ 店铺报价，按交付形态解耦并计算同口径最低价
- 每小时探活中转站：可用率、TTFT P50、Prompt Cache 命中率与鹈鹕测智 SVG
- 免鉴权只读 REST API、不可变静态 JSON 快照与内置只读 MCP Server（5 个工具）
- Docker Compose 一键自托管，MIT 协议

## 适用场景

- 选购 ChatGPT/Claude 等订阅前对比多渠道实时有货报价
- 接入第三方 API 中转站前核验 7 天可用率与真实缓存命中率
- 通过 REST API/静态快照/MCP 把实时价格数据接入脚本或 AI Agent
- 用 Docker Compose 自托管一套比价与监控站点

## 场景标签

 · 领域:AI 工具生态/比价与监控

## 证据(README 行号)

> L48: AI Price Memory 围绕「**买前比价、用前验质、程序可接**」提供一整套公开决策入口：
> L53: |**API 中转站与鹈鹕测智**|每小时对 35+ 中转站进行真实模型探活，公开响应耗时、站点 PING、7 天可用率、首字延迟 P50、**24h 重复输入缓存命中率（Prompt Cache）** 与「鹈鹕骑自行车」SVG 
> L6:  聚合 1,055+ 公开店铺、 43,500+ 条实时报价，覆盖 ChatGPT Plus / Pro / Business、Claude Pro / Max、Gemini Pro / Ultra、Grok、Cursor 等主流 

## 星数曲线

```mermaid
xychart-beta
    title "BeterXie/ai_price_radar 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 35 --> 91
    line [39, 40, 42, 45, 46, 48, 49, 52, 54, 56, 57, 59, 62, 66, 68, 75, 79, 80, 81, 82, 87, 87]
```

2026-11-26 39 → 2026-12-25 87（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2b5e5e6a3e30` · [字段定义](../../DATASET.md)*
