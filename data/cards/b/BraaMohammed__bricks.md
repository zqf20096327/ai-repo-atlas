# BraaMohammed/bricks

⭐ 96 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/BraaMohammed/bricks) · [官网](https://usebricks.xyz) · 个人维护

**自托管的 Clay 替代品：本地运行的线索 enrichment 与冷邮件自动化表格**

Bricks 是一个自托管的数据表格工具，每列可配置为 AI 提示、自主网页搜索 agent、Puppeteer 脚本或 JavaScript 公式，用于线索 enrichment、邮箱查找验证与外联邮件生成。核心机制包括：双 agent（writer/prospect）循环打磨外联文案、验证 API 瀑布（Hunter→MillionVerifier→QuickEmailVerification）、本地 Puppeteer 隐身浏览器池，以及一个 OpenAI 兼容的免费推理网关（6 个免费层级服务商自动故障转移）。需 Node 18+ 与 npm，后端本地运行，前端已部署或可自托管；使用 Chromium 浏览器需关闭本地网络访问限制。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每列可编程：AI 提示、搜索 agent、Puppeteer 脚本、JS 公式
- 双 agent（writer/prospect）循环直到文案被 persona agent 认可
- OpenAI 兼容网关 /api/ai/v1，瀑布式调用 6 个免费层级推理服务商
- 本地 Puppeteer 隐身浏览器池，网络层屏蔽 30+ 分析/追踪域名

## 适用场景

- 给 CSV 中的公司列表补充最新融资信息等字段
- 批量查找并验证可送达的潜在客户邮箱
- 在本地压力测试后生成外联邮件文案
- 用本地模型零成本运行 AI enrichment 列

## 场景标签

`网页抓取` `AI 写作` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Bricks is the open-source Clay.com alternative for lead enrichment, cold email and outreach automation, running en
> L9: Bricks runs the same workflows — web scraping, AI agents, browser automation, data synthesis — entirely on your own 
> L26: Two agents run in a loop:

## 星数曲线

```mermaid
xychart-beta
    title "BraaMohammed/bricks 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 71 --> 99
    line [73, 74, 75, 76, 80, 82, 85, 89, 90, 92, 93, 95, 96, 97, 96, 96]
```

2026-11-21 73 → 2026-12-17 96（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f2fdab8dbfee` · [字段定义](../../DATASET.md)*
