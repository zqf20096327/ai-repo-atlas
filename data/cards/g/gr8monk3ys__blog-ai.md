# gr8monk3ys/blog-ai

⭐ 58 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/gr8monk3ys/blog-ai) · [官网](https://blog-ai.vivancedata.com) · 个人维护

**面向写作者的多阶段长文/书籍生成与发布流水线**

Next.js + FastAPI 构建的内容生成系统：以多次小粒度 LLM 调用组成流水线，依次完成联网检索（最多 8 个引用来源）、大纲、逐节起草（携带品牌语调摘要与研究上下文）、校对与人性化改写，另有两个可选阶段——SEO 迭代改写至分数达标、逐条声明事实核查。各阶段为独立函数并带测试，前端经 server-sent events 展示每个阶段执行情况。含 Clerk 认证、Stripe 订阅计费、Neon/Postgres 存储；Clerk 与数据库在开发环境可不配置，回退为公开路由与内存存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流水线式多阶段生成：研究→大纲→逐节起草→校对→人性化
- SEO 打分迭代改写与逐条声明事实核查（可选阶段）
- OpenAI/Anthropic/Gemini 统一封装在 generate_text() 后，含重试与超时处理
- 以 SSE 实时展示各阶段执行状态及未运行原因

## 适用场景

- 按训练好的品牌语调批量生成长篇博客文章
- 生成整本书稿并保留引用来源
- 对生成内容做逐条事实核查与 SEO 优化

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Generates long-form blog posts and books in a trained brand voice, then publishes them.
> L7: prompt. A post is researched (web search, up to 8 cited sources), outlined, written one
> L24: apps/web/        Next.js 16 app (Clerk auth, Sentry, Neon via route handlers)

## 星数曲线

```mermaid
xychart-beta
    title "gr8monk3ys/blog-ai 星数(近 2 点)"
    x-axis ["2026-12-10", "2027-01-01"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-10 58 → 2027-01-01 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a24f5ae214d8` · [字段定义](../../DATASET.md)*
