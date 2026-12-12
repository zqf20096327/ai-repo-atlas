# responsible-ai-collaborative/aiid

⭐ 284 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/responsible-ai-collaborative/aiid) · [官网](https://incidentdatabase.ai) · 组织维护

**人工智能事故数据库：收录与编目 AI 事故事件**

AI Incident Database 是一个开源的 AI 事故数据库项目，目标是识别、定义并编目人工智能事故，面向希望贡献数据、摘要、分类法（taxonomy）或应用社区的全球贡献者。README 主要内容为贡献流程：通过 GitHub issue 与 PR 协作（Create Issue→Assign→Review and Publish），采用 do-ocracy 开发模式。站点架构为 Gatsby 前端托管在 Netlify，Algolia 搜索，Prismic CMS，MongoDB 存储，并提供需登录的只读 GraphQL API 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接受四类贡献：数据变更、程序化生成摘要、分类法、数据库应用
- GitHub issue/PR 工作流，do-ocracy 开发模式
- Gatsby+Netlify 服务器架构，MongoDB 与 Algolia 同步
- 提供需登录账号的只读 GraphQL 端点

## 适用场景

- 查询已收录的 AI 事故记录与报告
- 向数据库提交新事故数据或分类法
- 基于数据库构建研究或产品集成（通过 GraphQL API）

## 场景标签

 · 领域:AI 安全/可信 AI 数据库

## 证据(README 行号)

> L18: Information about the goals and organization of the AI Incident Database can be found on the production website. Th
> L22: 3. Contribute a **new taxonomy** to the AI Incident Database. Details on taxonomies are available in the arXiv pape
> L83: The site architecture consists of these main components:

## 星数曲线

```mermaid
xychart-beta
    title "responsible-ai-collaborative/aiid 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 277 --> 285
    line [278, 279, 280, 281, 282, 283, 284, 284]
```

2026-11-13 278 → 2026-12-12 284（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9fc1b6e30f29` · [字段定义](../../DATASET.md)*
