# BraaMohammed/bricks

⭐ 98 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/BraaMohammed/bricks) · [官网](https://usebricks.xyz) · 个人维护

**本地自托管的 Clay 替代品，做线索充实与冷邮件自动化**

以表格为核心的自托管 GTM 工具：用户上传 CSV，每列可配置 AI 提示、自主网页搜索 agent、Puppeteer 脚本或 JavaScript 公式，覆盖线索充实、邮箱查找验证与双 agent 外联文案循环。数据与抓取全部在本机运行，使用用户自己的 API key 或经 Ollama 跑本地模型；后端内置 OpenAI 兼容网关，按 6 家免费档推理服务级联故障转移。需 Node.js 18+ 与 npm，前端已托管部署但后端需本地运行，Chromium 浏览器需手动放开本地网络限制。AGPL-3.0 许可。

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

- 列级可编程：AI 提示、搜索 agent、Puppeteer 脚本、JS 公式统一公式编辑器
- 双 agent 外联循环：writer 撰写、prospect 扮演线索审阅直至通过
- OpenAI 兼容网关 /api/ai/v1 跨 6 家免费档服务商级联与冷却跳过
- 邮箱查找经 Hunter→MillionVerifier→QuickEmailVerification 验证瀑布

## 适用场景

- 自托管的 B2B 线索数据充实与公司信息调研
- 批量查找并验证可送达的联系人邮箱
- 在发送前用 persona agent 压测外联邮件文案

## 场景标签

`浏览器自动化` `网页抓取` `AI 写作` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Bricks is the open-source Clay.com alternative for lead enrichment, cold email and outreach automation, running en
> L9: Bricks runs the same workflows — web scraping, AI agents, browser automation, data synthesis — entirely on your own 

## 星数曲线

```mermaid
xychart-beta
    title "BraaMohammed/bricks 星数(近 17 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 71 --> 100
    line [73, 74, 75, 76, 80, 82, 85, 89, 90, 92, 93, 95, 96, 97, 96, 97, 98]
```

2026-11-21 73 → 2026-12-19 98（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0bfde73d8295` · [字段定义](../../DATASET.md)*
