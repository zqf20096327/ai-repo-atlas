# davidleitw/fdem

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/davidleitw/fdem) · [官网](https://davidleitw.github.io/fdem/) · 个人维护 · 中文 README

**从文档按字段抽取结构化数据的微调模型与 Python 包**

fdem 包含两个从 Qwen3.5 微调的模型（fdem-4b、fdem-9b）和一个 Python 包：输入文本、页面图片或单页 PDF，按用户给出的字段列表（text/number/date 等 7 种类型，最多 20 个字段）输出类型化取值；文档未声明的字段返回 null 并给出原因；文本输入附带取值位置 spans，运行时返回 token 概率时附带 confidence。提供 HTTP API 与 extract_many 批量抽取，批量时利用 vLLM prompt cache 复用提示前缀。PDF 输入需要 Poppler。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Qwen3.5-4B/9B 微调的 fdem-4b/fdem-9b 两个抽取模型
- 未声明的字段返回 null 并附原因，文本取值带 spans 位置与文本校验
- extract_many 批量抽取共享 prompt 前缀，vLLM prompt cache 提升吞吐
- 提供 GGUF/MLX 变体，可经 llama.cpp、Ollama、LM Studio、MLX 运行

## 适用场景

- 从发票、收据中抽取发票号、日期、金额等字段
- 用同一字段列表批量处理一个文件夹的同版式文档
- 从扫描收据图片或 PDF 页面读取结构化字段
- 从 Pydantic 模型或 JSON Schema 定义抽取字段

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **fdem (Field-level Data Extraction Model)** reads one document and fills in the fields you list, such as an invoice
> L11: A document and a schema (invoice_number as text, total_due as number, due_date as date) go into fdem-4b or fdem-9b.
> L50: extractor = Extractor.vllm("fdem-9b")   # the folder you downloaded; the model itself runs in the vLLM server

## 星数曲线

```mermaid
xychart-beta
    title "davidleitw/fdem 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `eeb6d991e1ef` · [字段定义](../../DATASET.md)*
