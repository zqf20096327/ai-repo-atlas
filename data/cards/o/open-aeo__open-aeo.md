# open-aeo/open-aeo

⭐ 14 · TypeScript · NOASSERTION · 推送 2026-09-28 · [GitHub](https://github.com/open-aeo/open-aeo) · [官网](https://open-aeo-dashboard.pages.dev/) · 组织维护

**自托管的 AI 引用监测 MCP 服务器：追踪域名是否被 Perplexity 引用**

以 MCP 服务器形式运行的 AEO（Answer Engine Optimization）引用监测工具，在 Claude Desktop 或 Claude Code 内调用 7 个工具：单次引用检查、多查询批量报告、历史数据查看、竞品页面结构分析（FAQ/schema/内容深度）、带优先级的内容建议及竞品引用差距分析。调用 Perplexity API 读取 citations 数组判定引用，数据全部本地存储于 ~/.open-aeo/，无云端与遥测。需 Node.js >= 20 与 Perplexity API key（约 $5/千次请求）。目前仅支持 Perplexity，多引擎支持列为后续里程碑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 MCP 工具覆盖引用检查、批量报告、历史与竞品差距分析
- 竞品页面结构化分析（FAQ、schema 标记、内容深度、新鲜度信号）
- 数据全部本地存储，无云端同步与遥测
- port/adapter 架构，便于扩展新答案引擎

## 适用场景

- 检查我的域名在 Perplexity 回答中是否被引用
- 定期跑批量报告追踪引用历史变化
- 分析压过我的竞品页面为何被引用并获取改进任务清单

## 场景标签

 · 领域:营销/SEO 监测工具

## 证据(README 行号)

> L3: An open-source AEO (Answer Engine Optimization) citation monitor built as an MCP server.
> L20: open-aeo is the self-hosted, open alternative — runs locally, costs cents per report, no subscription.
> L117: Perplexity came first because its API returns a clean `citations` array, making detection reliable. ChatGPT Search

## 星数曲线

```mermaid
xychart-beta
    title "open-aeo/open-aeo 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-20 10 → 2026-12-31 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e01460f7ef66` · [字段定义](../../DATASET.md)*
