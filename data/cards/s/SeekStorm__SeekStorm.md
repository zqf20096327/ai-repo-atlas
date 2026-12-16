# SeekStorm/SeekStorm

⭐ 1,945 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/SeekStorm/SeekStorm) · [官网](https://seekstorm.com) · 组织维护

**Rust 实现的向量与词法混合搜索库及多租户搜索服务器**

用 Rust 编写的进程内搜索库与多租户搜索服务器，提供词法（BM25F）、向量（IVF ANN）与混合搜索（RRF 融合），支持过滤、分面、地理搜索、纠错与实时索引。可嵌入应用作为库、以 REST API 服务器运行，或通过内置 MCP server 供 AI agent 与 RAG 检索。支持 CSV/JSON/NDJSON/PDF 数据摄入，附带内嵌 Web UI 与多语言客户端 SDK，Apache 2.0 许可，2020 年起用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎架构：倒排索引与 IVF ANN 索引，支持逐查询选择词法/向量/混合模式（RRF 融合）
- 真实时索引：文档在 commit 前后即可被搜索，无 segment 合并
- 内置 MCP server，向 AI agent 暴露搜索、索引与文档摄入工具
- 6 种分词器含中文分词，39 种语言词干化，SIMD 加速（AVX2/NEON）

## 适用场景

- 为应用或网站搭建支持分面、纠错与即时搜索的站内搜索
- 为 RAG 与 agent 提供经 MCP 的混合检索
- 对本地 JSON/CSV/NDJSON/PDF 数据建索引并搜索
- 以库形式嵌入应用，无需运行独立服务器

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L4: Embed as a library, run as a multi-tenant server, or give your agents search via MCP.
> L48: |🤖 **Agent-ready**|Built-in MCP server for RAG and agentic search.|
> L95: * MCP server for agentic search

## 星数曲线

```mermaid
xychart-beta
    title "SeekStorm/SeekStorm 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1937 --> 1946
    line [1938, 1939, 1938, 1939, 1941, 1942, 1941, 1942, 1943, 1942, 1943, 1944, 1945, 1945]
```

2026-11-17 1,938 → 2026-12-16 1,945（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `fb5b0cc506c6` · [字段定义](../../DATASET.md)*
