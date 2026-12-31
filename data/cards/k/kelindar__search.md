# kelindar/search

⭐ 565 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kelindar/search) · 个人维护

**Go 嵌入式向量检索库：余弦相似度搜索与本地/云端文本嵌入**

Go 库，提供 Q8 量化的余弦相似度向量索引，面向中小规模数据集，支持持久化。分三个模块：核心 search 无原生依赖；llama 模块通过 llama.cpp 与 purego 从本地 GGUF 模型生成嵌入（示例含 MiniLM 模型）；openai 模块经标准库调用 OpenAI 兼容 API（含 OpenRouter）。核心库与嵌入模块通过 go.mod 隔离，支持自定义 Embedder 接口。使用本地嵌入需编译 llama.cpp 封装库，版本 2 索引文件格式需重建 v1 索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Q8 量化向量索引，点积近似余弦相似度，支持持久化与并发查询
- llama 模块读取 GGUF 模型本地生成嵌入，零 GPU 层时用 CPU 运行
- openai 模块支持 OpenAI 兼容 API 与 OpenRouter，批量嵌入按输入顺序返回
- 自定义 Embedder 接口：任何返回 []float32 的函数均可作为向量来源

## 适用场景

- 在 Go 应用内为文档生成嵌入并做语义搜索
- 不依赖外部服务、用本地 GGUF 模型计算文本向量
- 切换云端嵌入服务商（OpenAI/OpenRouter）或自研嵌入函数

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L9: # Vector search and embeddings
> L17: |`github.com/kelindar/search`|Vector indexing, search, and persistence. No native library required.|
> L18: |`github.com/kelindar/search/llama`|Local GGUF embeddings through llama.cpp and purego.|

## 星数曲线

```mermaid
xychart-beta
    title "kelindar/search 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-23", "2026-12-31"]
    y-axis "stars" 560 --> 566
    line [561, 562, 563, 564, 565, 565]
```

2026-12-02 561 → 2026-12-31 565（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `199f6fff7ea8` · [字段定义](../../DATASET.md)*
