# LetsFG/LetsFG

⭐ 2,345 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/LetsFG/LetsFG) · [官网](https://letsfg.co) · 组织维护

**让 AI agent 搜索并代订机票酒店的服务（MCP server + API）**

面向旅行者的机票酒店搜索与代订服务：用户在 Claude/ChatGPT 等 agent 中发起自然语言查询，服务返回三个筛选后的选项，用户批准后由其 booking agent 以用户名义完成出票并确认后扣款。接入方式为 MCP server 与 REST Developer API（含免费沙箱），提供 OAuth 动态注册、航班准点历史检查、整程成本估算（行李/接驳）与延误跟踪。排名逻辑开源为 sdk/js/src/ranking.ts。预订失败不收费，人工介入异常处理。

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

- MCP server 与 Developer API（REST）两种接入方式，含免费预订沙箱
- 航班整程成本核算：行李、接驳、拆分票与准点/取消历史
- 支持 15 种语言查询与价格变动先确认机制
- 酒店比价数据与排名代码 sdk/js/src/ranking.ts 开源

## 适用场景

- 在 Claude 里用一句话搜索并代订最便宜的航班
- 同一酒店在多个渠道间比价后再下单
- 为自己的 agent 或应用集成机票酒店搜索预订能力
- 下单后跟踪延误、取消并获取改签选项

## 场景标签

 · 领域:旅行/预订服务

## 证据(README 行号)

> L52: Tell your AI where. We find the best flight and hotel, check every detail and book it. You just go.
> L195: **Building an agent or an app?** Use the MCP server at `https://letsfg.co/mcp`, the same one Claude uses. Your
> L201: **Building a high-volume product?** Use the Developer API: REST search, booking and hotels, with a free sandbox

## 星数曲线

```mermaid
xychart-beta
    title "LetsFG/LetsFG 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2290 --> 2350
    line [2295, 2296, 2298, 2301, 2302, 2306, 2305, 2308, 2313, 2315, 2317, 2319, 2321, 2325, 2326, 2331, 2332, 2334, 2336, 2339, 2344, 2345, 2345]
```

2026-11-22 2,295 → 2026-12-21 2,345（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c1baf3f6f34c` · [字段定义](../../DATASET.md)*
