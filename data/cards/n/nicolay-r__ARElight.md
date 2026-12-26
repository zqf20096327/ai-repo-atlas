# nicolay-r/ARElight

⭐ 39 · Jupyter Notebook · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nicolay-r/ARElight) · [官网](https://link.springer.com/chapter/10.1007/978-3-031-56069-9_23) · 个人维护

**对大规模文档中命名实体间情感态度做细粒度抽取的应用**

基于 AREkit 框架的文本分析应用：对文档中的命名实体对推断情感态度关系，支持通过 DeepPavlov 或 Transformers 的 NER 模型识别实体，可选 NLTK 句子切分、PyMystem 词元化与 googletrans 翻译后端处理非英文文本；关系分类可经 bulk-chain 使用 LLM（默认 Replicate 上的 meta-llama-3-70b-instruct），结果以 gzip 压缩的 TSV 输出。提供 Python API 与 CLI 两种入口，配套 ECIR-2024 demo 论文与在线 DEMO，GUI 服务端由独立的 ARElight-server 仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 AREkit 的实体间情感态度关系抽取，支持 API 与 CLI 两种入口
- NER 支持DeepPavlov 与 Transformers 两类模型框架
- 关系分类可接入 LLM（bulk-chain，默认 Replicate 的 llama-3-70b-instruct）
- 支持 CSV 批量文档采样与翻译后端处理非英文文本

## 适用场景

- 从新闻或长文本集合中抽取实体间的情感态度
- 批量分析 CSV 语料中的实体关系并导出 TSV 结果
- 对非英文文本先翻译再做态度关系推断

## 场景标签

 · 领域:自然语言处理/信息抽取

## 证据(README 行号)

> L11: ARElight is an application for a granular view onto sentiments between mentioned named entities
> L88: * `bulk_chain` -- LLM framework, utilized for relations classification) [[bulk-chain]](https://github.com/nicolay-r
> L101: * AREkit [[github]](https://github.com/nicolay-r/AREkit)

## 星数曲线

```mermaid
xychart-beta
    title "nicolay-r/ARElight 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-27 39 → 2026-12-26 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ab413e41d1a4` · [字段定义](../../DATASET.md)*
