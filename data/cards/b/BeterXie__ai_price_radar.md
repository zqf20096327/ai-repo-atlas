# BeterXie/ai_price_radar

⭐ 93 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/BeterXie/ai_price_radar) · [官网](https://ai.pricememo.cn/) · 个人维护 · 中文 README

**给 AI 订阅买家与开发者提供比价与中转站实测数据**

聚合 1,055+ 公开店铺的 43,500+ 条报价，覆盖 ChatGPT、Claude、Gemini、Grok、Cursor 等订阅，按交付形态（直充/成品号/卡密）拆分口径并计算可比最低价，提供 7/30/90 天走势与降价榜；每小时对 35+ API 中转站探活，记录可用率、首字延迟、Prompt Cache 命中率与 SVG 作画实测。提供只读 REST API、静态快照流与内置 MCP Server。不参与交易、不代收款，代码 MIT 开源，可 Docker Compose 自托管。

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

- 1,055+ 店铺报价聚合，按交付形态解耦计算可比最低价
- 每小时中转站探活：可用率、TTFT P50、Prompt Cache 命中率
- 内置零凭证只读 MCP Server（5 个工具）与免鉴权 REST API
- 原子快照发布：SQLite 校验后切换至 PostgreSQL

## 适用场景

- 买 ChatGPT Plus / Claude Pro 前对比多渠道实时有货报价
- 接入第三方 API 中转站前查看 7 天可用率与缓存命中率
- 通过 Atom 订阅或静态快照把价格数据接入自动化脚本
- 用 Docker Compose 自托管一套比价站

## 场景标签

 · 领域:电商比价/数据监测

## 证据(README 行号)

> L56: |**开放 API / Agent / MCP**|免鉴权只读 REST API、无账号 Atom 价格监控订阅、`/.well-known/price-radar.json` 不可变静态快照流，以及可本地运行的只读 MCP Se
> L62: - **需要接入第三方 API 中转站的开发者与团队**：不再盲信宣传倍率，直接对照 7 天可用率、首字延迟 P50、24h Prompt Cache 真实命中率与近 7 天「鹈鹕测智」实测输出。
> L152:     B --> C["SQLite 校验与规则/LLM 分类"]

## 星数曲线

```mermaid
xychart-beta
    title "BeterXie/ai_price_radar 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 48 --> 97
    line [52, 54, 56, 57, 59, 62, 66, 68, 75, 79, 80, 81, 82, 87, 90, 91, 92, 93, 93]
```

2026-12-04 52 → 2027-01-02 93（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a9526be0e5a2` · [字段定义](../../DATASET.md)*
