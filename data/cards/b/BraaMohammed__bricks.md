# BraaMohammed/bricks

⭐ 99 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/BraaMohammed/bricks) · [官网](https://usebricks.xyz) · 个人维护

**本机运行的销售线索富集与冷邮件自动化表格工具**

Bricks 以表格为核心界面做销售线索富集：列可配置为 AI 提示、自主网页研究 agent、AI 邮箱查找、Puppeteer 脚本或 JavaScript 公式，结果写入单元格。后端为本地 Next.js API，内置 Puppeteer 隐身浏览器池、邮箱验证瀑布（Hunter/MillionVerifier/QuickEmailVerification）与 OpenAI 兼容推理网关。用户自备 API key，也可通过 Ollama 运行本地模型；前端可使用官方托管页面，后端需本地运行。README 附负责任使用免责声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 列级 AI 提示、自主搜索 agent、Puppeteer 脚本与 JavaScript 公式
- 双 agent 外联循环：写作者与扮演潜在客户的 agent 互相审稿
- OpenAI 兼容网关 /api/ai/v1 跨 6 个免费档推理服务商级联
- Provider Mode 无 LLM 的确定性查找：找人/找邮箱/找电话/验邮箱

## 适用场景

- 上传 CSV 后按列批量富集公司融资、联系人信息
- 无第三方邮箱工具地查找并验证可送达的商务邮箱
- 在发送前用角色扮演 agent 压测冷邮件文案

## 场景标签

`浏览器自动化` `网页抓取` `AI 写作` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Bricks runs the same workflows — web scraping, AI agents, browser automation, data synthesis — entirely on your own 
> L16: Bricks spins up a search agent that creates queries, hits the `/api/search` and `/api/reader` backend endpoints, re
> L30: ### Dual-Agent Outreach System

## 星数曲线

```mermaid
xychart-beta
    title "BraaMohammed/bricks 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25"]
    y-axis "stars" 73 --> 101
    line [75, 76, 80, 82, 85, 89, 90, 92, 93, 95, 96, 97, 96, 97, 98, 99, 99]
```

2026-11-26 75 → 2026-12-25 99（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c5ccee781024` · [字段定义](../../DATASET.md)*
