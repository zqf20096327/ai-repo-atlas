# AgriciDaniel/dataforseo-agent

⭐ 40 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/AgriciDaniel/dataforseo-agent) · [官网](skool.com/ai-marketing-hub-pro) · 个人维护

**终端 SEO 问答 Agent：自然语言换取 DataForSEO 图表并先报价**

运行于终端的 AI Agent 应用：将自然语言 SEO 问题路由为 DataForSEO API v3 的调用（覆盖 12 个 API、576 个端点，每个 API 配一个专职子 Agent），并在发起任何付费请求前展示目录价并等待确认；应用层强制会话预算（默认 $1）并将花费写入磁盘，重启不重置。结果以 16 种终端图表呈现（含本地 SEO geogrid 地图与美国州图），可导出 CSV 与单文件 HTML 报告。依赖 Bun、Python 3、Node 22+ 与 DataForSEO 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 付费调用前双重确认：Agent 估价 + 应用展示目录价并等待接受
- 应用层硬会话预算（默认 $1），并发子 Agent 共享计数且重启不清零
- 12 个 API 各配专职子 Agent，576 个端点经实机测试
- 16 种终端图表类型，支持 CSV 导出与单文件 HTML 报告

## 适用场景

- 用自然语言查关键词搜索量、难度与创意
- 检查网站与竞品的外链差距和 Google 排名
- 本地商户查看 Google Maps 各区域排名分布

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L15: **DataForSEO Agent turns an SEO question into the right DataForSEO API calls, asks before it spends, and shows the 
> L6:  It picks the cheapest correct API call and shows you the price before it spends a cent.
> L21: - **All of DataForSEO:** 576 active v3 endpoints across 12 APIs, every one live-tested, with a specialist agent per

## 星数曲线

```mermaid
xychart-beta
    title "AgriciDaniel/dataforseo-agent 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-23"]
    y-axis "stars" 25 --> 41
    line [26, 28, 29, 30, 31, 32, 33, 34, 36, 37, 38, 39, 40, 40]
```

2026-11-24 26 → 2026-12-23 40（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `da6d0fc9b380` · [字段定义](../../DATASET.md)*
