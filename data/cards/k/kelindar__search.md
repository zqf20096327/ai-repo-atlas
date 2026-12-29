# kelindar/search

⭐ 565 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kelindar/search) · 个人维护

**Go 嵌入式向量检索库：Q8 索引+本地/云端嵌入**

面向中小数据集的 Go 向量索引库，按余弦相似度做 Q8 量化检索并支持持久化；核心模块无原生依赖，嵌入来源可选：llama 子模块通过 llama.cpp 加载 GGUF 模型本地生成嵌入（GPU 层数为零时走 CPU），openai 子模块经 OpenAI 兼容 API（含 OpenRouter）获取云端嵌入，两者都满足自定义 Embedder 接口。版本 2 文件格式与 v1 不兼容，升级需重建索引；使用本地嵌入需自行编译原生库并放置到平台搜索路径。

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

- Q8 量化向量索引，归一化后以点积近似余弦相似度检索
- llama 子模块经 llama.cpp/purego 本地生成 GGUF 嵌入，可配 GPU 层数
- openai 子模块支持 OpenAI 兼容 API 与 OpenRouter，仅用标准库
- 任意返回 []float32 的函数可作为自定义嵌入提供者接入索引

## 适用场景

- 在 Go 服务内为文档建向量索引并做语义搜索
- 用本地 GGUF 模型离线生成文本嵌入
- 通过 OpenAI/OpenRouter 云端嵌入配合自定义维度与请求头

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: A Q8 vector index for cosine similarity search for small and medium datasets, with optional local and cloud embeddi
> L15: |`github.com/kelindar/search`|Vector indexing, search, and persistence. No native library required.|
> L16: |`github.com/kelindar/search/llama`|Local GGUF embeddings through llama.cpp and purego.|

## 星数曲线

```mermaid
xychart-beta
    title "kelindar/search 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-23", "2026-12-29"]
    y-axis "stars" 560 --> 566
    line [561, 562, 563, 564, 565, 565]
```

2026-11-30 561 → 2026-12-29 565（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a4b570a50ad0` · [字段定义](../../DATASET.md)*
