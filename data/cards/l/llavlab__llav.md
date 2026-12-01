# llavlab/llav

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/llavlab/llav) · [官网](https://llav.app) · 组织维护

**开放 4B 决策模型与 RAG 检索引擎：问题输入、相关性概率输出**

llav 是一套以概率判定为核心的决策模型与检索系统：llav 4B（基于 Qwen3-Reranker-4B 微调，Apache-2.0 权重在 Hugging Face 发布）对「候选段落是否为回答问题所需的证据」输出 P(yes)，权重附带 calib.json 的 Platt 校准参数。llavRAG 检索引擎用 llav 4B 作为判定器做多轮搜索，支持 PDF/DOCX/Markdown/HTML 索引、CLI 与 MCP server，可在 Apple silicon 或 NVIDIA GPU 本地运行；另有未开源权重的 llav 27B 托管云 API（商业）。论文标注 coming soon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llav 4B 对问题+候选段落输出 P(yes)，条件化于最多 10 条已找到证据
- llavRAG 多轮搜索：每题约 318 次判定，支持 CLI、MCP server 与本地运行
- 权重附带两组 Platt 校准参数，输入截断 2,048 token
- fresh-2 测试集（1,200 题）R@10 95.0 / AE@10 87.6

## 适用场景

- 对本地文档库做多跳问题检索并返回带概率的来源段落
- 在自有管线中用 transformers/MLX 加载权重对三元组打分排序
- 通过 MCP server 在 agent 流程中接入搜索/获取段落/列出来源

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: llav models return a probability for each question they are asked, not generated text. The open model, **llav 4B**,
> L7: the evidence found so far. llav 4B is the judge inside **llavRAG**, our open retrieval engine.
> L35: **With llavRAG (recommended).** llavRAG indexes a folder of documents (PDF, DOCX, Markdown, HTML, text). It runs a

## 星数曲线

```mermaid
xychart-beta
    title "llavlab/llav 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5db1ccb37f21` · [字段定义](../../DATASET.md)*
