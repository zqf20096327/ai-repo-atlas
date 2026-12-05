# BraaMohammed/bricks

⭐ 90 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/BraaMohammed/bricks) · [官网](https://usebricks.xyz) · 个人维护

**本地运行的开源 Clay 替代品：表格化线索富集与外联自动化**

自托管的表格式数据富集与外联工具，前端已部署、后端 API 在本机运行：每列可配置自主网页研究 agent、AI 邮箱查找（多验证 API 瀑布）、双 agent 外联迭代写作（writer/prospect 循环审稿）、Puppeteer 隐身抓取或 JavaScript 公式。后端内置 OpenAI 兼容网关，跨 6 个免费档推理服务商自动 failover；支持自带 API key 或经 Ollama 运行本地模型。安装需 Node 18+ 与 npm 克隆启动后端，Chromium 浏览器需手动放行本地网络访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 列级配置：AI 提示、搜索 agent、Puppeteer 脚本、JS 公式
- OpenAI 兼容网关 /api/ai/v1 跨 6 个免费档服务商瀑布 failover
- 双 agent 外联系统：writer 写作、prospect 扮演线索角色审稿直至通过
- 邮箱查找走 Hunter→MillionVerifier→QuickEmailVerification 验证瀑布

## 适用场景

- 上传 CSV 给公司列批量补全最新融资信息
- 为销售线索批量查找并验证可送达邮箱
- 在发送前用扮演式 agent 压测冷外联话术

## 场景标签

`浏览器自动化` `网页抓取` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Bricks is the open-source Clay alternative for lead enrichment and outreach automation, running entirely on your o
> L9: Bricks runs the same workflows — web scraping, AI agents, browser automation, data synthesis — entirely on your own 
> L16: Bricks spins up a search agent that creates queries, hits the `/api/search` and `/api/reader` backend endpoints, re

## 星数曲线

```mermaid
xychart-beta
    title "BraaMohammed/bricks 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 72 --> 91
    line [73, 74, 75, 76, 80, 82, 85, 89, 90]
```

2026-11-21 73 → 2026-12-05 90（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6d5186f7daab` · [字段定义](../../DATASET.md)*
