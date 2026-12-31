# gr8monk3ys/blog-ai

⭐ 58 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/gr8monk3ys/blog-ai) · [官网](https://blog-ai.vivancedata.com) · 个人维护

**为内容创作者训练品牌口吻生成博客与书籍并发布的工具**

Next.js Web 应用加 FastAPI 后端加浏览器扩展，生成训练过品牌口吻的长文博客与书籍并发布。生成是流水线：联网检索（最多 8 个引用来源）、大纲、按节撰写、校对与人性化，另有可选的 SEO 循环和逐条事实核查。每个阶段是 apps/api/src/ 下的独立函数并带测试，可通过 OpenAI/Anthropic/Gemini 三个提供商的统一 generate_text() 调用，含重试与限速。支持本地 Bun+Python 运行、Vercel 部署，含 Stripe 计费与测试购买脚本。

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

- 小步 LLM 调用流水线：研究、大纲、逐节撰写、校对、人性化
- 可选 SEO 改写循环与逐条事实核查阶段
- 多提供商统一 generate_text() 接口，含重试与限速
- Stripe 测试模式购买路径可一条命令本地走通

## 适用场景

- 按品牌口吻批量生成引用来源的长文博客
- 生成带 SEO 优化与事实核查的书籍内容
- 本地或 Vercel 上自托管内容生成流水线

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Generates long-form blog posts and books in a trained brand voice, then publishes them.
> L6: The design decision that matters: generation is a pipeline of small LLM calls, not one
> L11: diagnosable and swappable. Providers (OpenAI, Anthropic, Gemini) sit behind one

## 星数曲线

```mermaid
xychart-beta
    title "gr8monk3ys/blog-ai 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-31"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-10 58 → 2026-12-31 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `97b8a4939002` · [字段定义](../../DATASET.md)*
