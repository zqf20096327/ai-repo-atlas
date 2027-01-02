# MuhammadTanveerAbbas/kanbi

⭐ 16 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/MuhammadTanveerAbbas/kanbi) · [官网](https://kanbi.vercel.app) · 个人维护

**给个人开发者/小团队的 AI 看板：从笔记/PDF/URL 抽取任务**

基于 Next.js 与 Supabase 的 SaaS 看板应用：用户粘贴文本、上传 PDF 或提供公开网页 URL，应用调用 OpenAI 兼容的语言模型抽取行动项并生成看板。工作负载评分、截止日期聚类、自动驾驶日程等计算由确定性 TypeScript 完成，不依赖模型；模型仅负责任务识别与看板问答。AI 运行时通过适配器层解耦，按请求从运行时的模型目录动态发现模型；无 AI 配置时应用以降级模式运行，抽取回退为解析列表行，助手回退为规则回复。含 Stripe 免费/付费分层与用量限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从文本/PDF/URL 抽取任务并生成看板
- OpenAI 兼容运行时可插拔，按请求动态发现模型并自动轮换候选
- AI 不可用时降级运行：列表解析回退与规则式助手回复
- Stripe 免费/Premium 分层，用量限制经 RLS 与限流强制

## 适用场景

- 把散乱会议笔记整理成可执行的看板
- 从 PDF 报告或网页中提取行动项
- 跟踪每周工作负载与截止日期
- 自托管并接入本地 open-weight 模型运行时

## 场景标签

`文档解析` `文档问答` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **AI-powered Kanban board that turns notes, PDFs, and URLs into organized tasks in seconds**
> L19: Kanbi turns raw, unstructured notes into an actionable task board. Paste text, upload a PDF, or give it a public we
> L62: |AI|Any OpenAI-compatible open-weight runtime, model discovered per request|

## 星数曲线

```mermaid
xychart-beta
    title "MuhammadTanveerAbbas/kanbi 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-04 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `985eb50818f5` · [字段定义](../../DATASET.md)*
