# LetsFG/LetsFG

⭐ 2,359 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/LetsFG/LetsFG) · [官网](https://letsfg.co) · 组织维护

**让 ChatGPT/Claude 等 AI agent 搜索并预订机票与酒店的工具**

LetsFG 提供机票与酒店预订服务：通过托管 MCP 服务器接入 ChatGPT、Claude、Perplexity、Hermes Agent 等 AI agent，用户在对话中提出需求，AI 返回三个候选方案，用户批准后在 letsfg.co 支付完成出票。支持 200 余家航司的实时票价查询、酒店先订后付、降价重订退差价、价格监控、航班准点历史检查与 15 种语言。为开发者提供 Python 与 JS SDK、OAuth 接入指南和带沙箱的 REST Developer API，航班排序代码开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 MCP 服务器（https://letsfg.co/mcp），支持任意 MCP 客户端接入
- ChatGPT 官方应用、Claude connector 目录 Anthropic 验证、Hermes Agent 市场上架
- 酒店先订后付与降价自动重订退差价机制
- Python + JS SDK、OAuth（动态客户端注册、PKCE）与免费沙箱 Developer API

## 适用场景

- 在 ChatGPT 或 Claude 中用自然语言搜索并预订机票
- 通过 AI 比价预订酒店，支持先订后付
- 为自己的 agent 或应用集成航班/酒店搜索与预订 API
- 设置价格监控，追踪航班延误与取消并获取改签选项

## 场景标签

 · 领域:旅行/预订服务

## 证据(README 行号)

> L9: Ask ChatGPT or Claude, press Approve, get your ticket.
> L216: **Building an agent or an app?** Use the MCP server at `https://letsfg.co/mcp`, the same one ChatGPT and Claude us
> L254: *Open source · MIT License*

## 星数曲线

```mermaid
xychart-beta
    title "LetsFG/LetsFG 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2311 --> 2363
    line [2315, 2317, 2319, 2321, 2325, 2326, 2331, 2332, 2334, 2336, 2339, 2344, 2345, 2346, 2348, 2352, 2351, 2353, 2357, 2358, 2359]
```

2026-12-03 2,315 → 2027-01-01 2,359（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a16628c9b41c` · [字段定义](../../DATASET.md)*
