# p10node/docflare-ai

⭐ 43 · TypeScript · MIT · 推送 2026-11-10 · [GitHub](https://github.com/p10node/docflare-ai) · 个人维护

**文档站一行脚本嵌入的 RAG 问答挂件，Cloudflare 全家桶免费运行**

部署到 Cloudflare Workers 的开源 RAG 问答组件：爬取 sitemap、按标题分块、bge-m3 生成嵌入存入 Vectorize，检索经 bge-reranker-base 两阶段重排后由 llama-3.1-8b 生成带来源的流式回答。一个部署支持多站点/多租户，聊天记录存 D1，内置 /admin 管理页注册站点、查看索引进度与用户提问。依赖 Cloudflare 免费额度（如 10k neurons/day），通过 bun 与 wrangler 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 <script> 标签嵌入，Shadow DOM 隔离，<10 KB 无依赖
- bge-m3 嵌入 + bge-reranker-base 重排的两阶段检索，覆盖 100+ 语言
- 多站点隔离：每站点独立 Vectorize namespace 并锁定域名
- 免费额度友好：分批可恢复索引、无相关内容时跳过 LLM

## 适用场景

- 给自己的文档站加一个可回答内容问题的 AI 搜索框
- 用免费额度替代按月收费的托管问答挂件
- 通过聊天记录查看用户在文档里搜什么、缺什么

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: Drop one `<script>` tag on your docs site and get a streaming RAG chatbot that answers from *your* content, with sou
> L28: |Embeddings + LLM|**Workers AI** (`bge-m3`, `bge-reranker-base`, `llama-3.1-8b-instruct-fp8`)|10k neurons/day|
> L62: **Chat**: the widget sends the question; the Worker embeds it, pulls the 20 closest chunks from the site's namespac

## 星数曲线

```mermaid
xychart-beta
    title "p10node/docflare-ai 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-21", "2026-12-01"]
    y-axis "stars" 41 --> 45
    line [43, 44, 42, 44, 43, 43]
```

2026-10-29 43 → 2026-12-01 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1a3f7d7eba8f` · [字段定义](../../DATASET.md)*
