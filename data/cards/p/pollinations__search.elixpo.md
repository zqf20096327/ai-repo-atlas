# pollinations/search.elixpo

⭐ 25 · Python · CC0-1.0 · 推送 2026-12-21 · [GitHub](https://github.com/pollinations/search.elixpo) · [官网](https://search.elixpo.com) · 组织维护

**开源自托管 AI 搜索引擎：联网检索并合成带来源的回答**

以 agentic 流程运行的联网搜索与 deep-research 引擎：解析用户问题后并行派出多个搜索代理检索网页、YouTube 与图片，抽取全文并打分，再合成一条带来源 URL 的流式回答。机制上提供 Redis 语义缓存（余弦相似度阈值 0.90）、两层多轮记忆（Redis 热窗口 + Huffman 压缩磁盘归档）、token 预算动态上下文注入、子查询分解的 deep search 模式，以及 PDF 导出。对外暴露 OpenAI 兼容 API 与 MCP 端点，可通过 Pollinations.ai 使用或自托管，MIT 许可，要求 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API（/v1/chat/completions）与 MCP 端点
- Redis 语义缓存（阈值 0.90）+ 多轮记忆与磁盘归档
- deep search：子查询分解并行检索后统一合成
- 每条回答附来源 URL 与全文抽取、相关性评分

## 适用场景

- 为聊天机器人或助手提供联网搜索与来源标注的后端
- 让支持 function calling 的模型接入网页/视频/图片检索
- 自托管一套可定制的 AI 搜索服务
- 做产品、食谱、新闻、地点等垂直场景搜索端点

## 场景标签

`聊天机器人` `RAG` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L3: **A curious, open-source AI search scout with real-time web research, RAG, and an OpenAI-compatible API.**
> L95: |**Semantic caching**|Redis DB0 with cosine similarity (threshold 0.90) — repeat queries resolve in <15ms|
> L103: OreoLook is available through Pollinations.ai and can also be self-hosted.

## 星数曲线

```mermaid
xychart-beta
    title "pollinations/search.elixpo 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-26"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-27 24 → 2026-12-26 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a13fafa5528b` · [字段定义](../../DATASET.md)*
