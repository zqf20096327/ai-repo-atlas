# pranjalparmar/fastdocparse

⭐ 13 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/pranjalparmar/fastdocparse) · 个人维护

**用 LLM 从半结构化文档抽取带溯源与置信度的结构化数据**

Python 库与 CLI，从发票、账单、报税表、简历、银行对账单等半结构化文档中抽取结构化数据，接入任意 OpenAI 兼容 LLM。核心机制是对每个字段做 grounding 校验：值是否在源文档文本中出现（grounded/ungrounded/missing_required/invalid_format/failed_check 五类标志），全部为确定性的字符串与规则校验，不产生额外 LLM 调用。文本来源为数字 PDF 文本层或本地 OCR，非视觉 LLM 管线；手写表格与多栏复杂排版为已知薄弱点。提供 CLI 与 Python API 两种使用路径，支持手写 JSON/YAML schema 或用自然语言生成 schema。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐字段 grounding 校验与五类置信标志（grounded/ungrounded/missing_required 等）
- 校验为确定性字符串/规则判定，无额外 LLM 调用
- 支持 Ollama 本地模型，文档不出本机
- 自然语言描述即可由 LLM 起草抽取 schema

## 适用场景

- 批量抽取发票、账单中的关键字段并标记需人工复核的幻觉值
- 合同/保险条款中需要证明字段来源于原文的抽取
- 用本地小模型离线处理含敏感信息的文档
- 用自然语言快速生成抽取 schema 后结构化解析简历

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: Extract structured data from semi-structured documents (invoices, bills, tax forms, resumes, bank statements, shipme
> L23: **Where it fits:** semi-structured documents with recurring fields (invoices, bills, tax forms, resumes, statements

## 星数曲线

```mermaid
xychart-beta
    title "pranjalparmar/fastdocparse 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b8c4fafc0788` · [字段定义](../../DATASET.md)*
