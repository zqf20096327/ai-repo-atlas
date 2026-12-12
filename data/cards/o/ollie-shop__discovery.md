# ollie-shop/discovery

⭐ 22 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ollie-shop/discovery) · [官网](https://ollie.shop/discovery-ai) · 组织维护

**电商体验发现工具：读分析数据、模拟购物，产出可证伪假设**

Rust CLI + TUI 形式的体验发现 harness：指向 checkout、storefront 或任意 web 应用后，读取 PostHog/Plausible/CSV/Parquet 等数据源，用 Playwright 驱动合成购物者浏览结账流程，输出带分段定位、规模估算（每月转化数）、证伪条件与验证计划的假设报告。分析流程按 profile 扩展（内置 commerce/shopify/vtex 等 8 种），支持任意 LLM 后端，可从 Claude Code 插件或 MCP 客户端调用。alpha 阶段，schema 与默认行为可能变化，假设需人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 合成购物者模拟浏览结账，带交易守卫（不下单、不输入支付数据）
- 输出带规模估算（low/central/high 每月转化数）与证伪器的假设
- 数据摄取时清洗 PII；支持 MCP 服务器接入任意数据系统
- profile 目录机制可在不重编译的情况下扩展平台适配

## 适用场景

- 分析回访移动用户结账流失的原因并给出可测试假设
- 在上线 A/B 测试前对结账页面做分段级问题排查
- 通过 MCP 客户端在既有 agent 工作流中调用分析任务

## 场景标签

`浏览器自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An open-source harness for experience discovery.**
> L6: Point it at a checkout, a storefront or any web app. It reads the data, browses like your
> L92: - **Your model.** `anthropic/…`, `openai/…`, `openrouter/…`, `deepseek/…`, `ollama/…`,

## 星数曲线

```mermaid
xychart-beta
    title "ollie-shop/discovery 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 21, 22, 22]
```

2026-12-05 18 → 2026-12-12 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1a10f9fe7407` · [字段定义](../../DATASET.md)*
