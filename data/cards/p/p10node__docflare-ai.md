# p10node/docflare-ai

⭐ 45 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/p10node/docflare-ai) · 个人维护

**一行 script 嵌入文档站的 RAG 问答搜索挂件**

面向文档站点作者的 Cloudflare Workers 单体应用：注册 sitemap 后由 cron 抓取页面，按标题分块、bge-m3 嵌入写入 Vectorize，问答时两阶段检索（20 条向量召回 + bge-reranker-base 重排，每页最多取 2 条）并流式输出带来源的答案，记录存 D1。前端是 <10 KB 的 Shadow DOM 挂件与 /admin 管理页。支持多站点隔离、100+ 语言、免费额度内分批索引；依赖 Cloudflare 账号，需 Bun 1.1+ 工具链部署。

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

- 两阶段检索：20 条向量召回后经 bge-reranker-base 交叉编码器重排
- bge-m3 嵌入覆盖 100+ 语言，问题语言与页面语言可不一致
- 多站点/多租户：每个站点独立 Vectorize namespace 并锁定域名
- 单 <script> 标签嵌入，Shadow DOM 隔离样式，含 /admin 管理界面

## 适用场景

- 给文档站加一个能回答站内内容的 AI 搜索框
- 在 Cloudflare 免费额度内自建文档问答机器人
- 集中查看用户提问记录，发现文档缺口

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Drop one `<script>` tag on your docs site and get a streaming RAG chatbot that answers from *your* content, with sou
> L62: **Chat**: the widget sends the question; the Worker embeds it, pulls the 20 closest chunks from the site's namespac

## 星数曲线

```mermaid
xychart-beta
    title "p10node/docflare-ai 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-04", "2026-12-05", "2026-12-19"]
    y-axis "stars" 42 --> 46
    line [44, 43, 44, 45, 45]
```

2026-11-20 44 → 2026-12-19 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `74b832a29322` · [字段定义](../../DATASET.md)*
