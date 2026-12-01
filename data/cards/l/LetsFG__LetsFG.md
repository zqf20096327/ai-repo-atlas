# LetsFG/LetsFG

⭐ 2,308 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/LetsFG/LetsFG) · [官网](https://letsfg.co) · 组织维护

**通过 Claude 等 AI agent 搜索并代订机票和酒店**

LetsFG 是一个机票与酒店预订服务，以 MCP 服务器和 REST 开发者 API 的形式接入 Claude、ChatGPT、Hermes Agent 等 AI 客户端：用户在对话中提出行程需求，服务返回三个候选方案，用户批准后由其预订代理以用户真实姓名完成出票，确认后才扣款。提供全程行程成本核算、航班准点历史查询、延误跟踪与改签选项，支持 15 种语言，排名逻辑以 TypeScript 开源。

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

- MCP 服务器（https://letsfg.co/mcp）供任意 MCP 客户端接入
- REST 开发者 API 含免费沙箱，可端到端模拟预订
- 按全程成本比价（行李、接送），输出三个候选方案及理由
- 确认后扣款、失败不收费，有人工监控每次预订

## 适用场景

- 在 Claude 对话中直接搜索并预订机票和酒店
- 比较同一家酒店在不同渠道的价格后再下单
- 为自建 agent 集成机票酒店搜索与预订能力
- 通过开发者 API 沙箱测试预订流程

## 场景标签

 · 领域:旅行/预订服务

## 证据(README 行号)

> L17:  Also in ChatGPT, Hermes Agent, Cursor, Claude Code and any MCP client
> L195: **Building an agent?** Use the MCP server at `https://letsfg.co/mcp`, the same one Claude uses: OAuth with
> L198: **Building a high-volume product?** Use the Developer API: REST search, booking and hotels, with a free sandbox

## 星数曲线

```mermaid
xychart-beta
    title "LetsFG/LetsFG 星数(近 26 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 2176 --> 2320
    line [2205, 2210, 2212, 2214, 2218, 2188, 2251, 2259, 2264, 2268, 2270, 2274, 2279, 2282, 2287, 2289, 2292, 2295, 2296, 2298, 2301, 2302, 2306, 2305, 2308, 2308]
```

2026-10-29 2,205 → 2026-12-01 2,308（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `67065177de70` · [字段定义](../../DATASET.md)*
