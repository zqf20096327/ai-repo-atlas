# ajaybe-ops/ghostapply-2027

⭐ 3 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ajaybe-ops/ghostapply-2027) · [官网](https://ghostapply-2027.vercel.app) · 个人维护

**自托管的求职发现、匹配与自动申请流水线**

由 Next.js 14 前端、FastAPI worker 与 Supabase Postgres（pgvector）组成的自托管求职流水线，覆盖发现（6 个远程职位板 RSS 抓取）、打分（768 维嵌入+余弦相似度+LLM 二次评估）、求职信生成、三级申请提交（ATS HTTP/邮件/Playwright 自动填写）、IMAP 回复追踪与学习反馈。默认人工审批、dry-run 开启，模型限流时降级为确定性模板。全部依赖声明为永久免费额度，运行成本声明为 $0/月。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六阶段流水线：Discover→Score→Tailor→Apply→Track→Learn
- 768 维 pgvector 嵌入 + LLM 二次打分，阈值 70/100
- 三级申请通道：ATS HTTP、邮件、Playwright 自动填写，默认需人工批准
- 模型链 Gemini 2.0 Flash → Groq Llama 3.3 70B → 本地 Ollama

## 适用场景

- 自托管聚合多个远程职位板的招聘信息并按简历匹配打分
- 基于简历事实生成求职信并半自动提交申请
- 通过 IMAP 自动分类面试/拒绝等回复并沉淀洞察

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A self-hosted, $0/month job-search pipeline.
> L8: Discover → Score → Tailor → Apply → Track → Learn.
> L71: |**Intelligence**|Gemini 2.0 Flash → Groq Llama 3.3 70B → local Ollama|provider free tiers|~15 RPM, 1M tokens/day|
> L84: |**Score**|768-d embeddings + cosine similarity, then an LLM second pass on the top candidates. Threshold 70/100.|S

## 星数曲线

```mermaid
xychart-beta
    title "ajaybe-ops/ghostapply-2027 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `248e6978c402` · [字段定义](../../DATASET.md)*
