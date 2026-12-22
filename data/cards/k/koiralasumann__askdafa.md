# koiralasumann/askdafa

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/koiralasumann/askdafa) · [官网](https://askdafa.com) · 个人维护

**回答尼泊尔税法问题的开源 RAG AI，附公开测试集**

AskDafa 面向尼泊尔所得税、TDS、薪资税与 VAT 的日常提问，支持英语与罗马化尼泊尔语，每条答案标注所依据的法条。实现为 RAG 脚本集合：从经校对的税法语料库建立索引检索片段，用 Ollama 本地运行的开源模型（Gemma 4 26B）生成回答，并用 cite_check.py 校验引用。提供 200 题公开测试集与盲评打分脚本。运行需 48GB 以上显存 GPU，属于研究发布，不构成税务建议。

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

- 答案自动标注法条引用，并用脚本逐词校验引用正确性
- 提供 200 题公开测试集与盲评打分流程
- 整库检索仅在本地 GPU 运行，不调用付费 AI 服务
- 内置修正案逐字切分工具，展示各条款修订内容

## 适用场景

- 查询尼泊尔个税、TDS、VAT 的法条依据与税率门槛
- 本地部署一套不依赖付费 API 的税法问答系统
- 复现或扩展公开测试集上的法律问答评测

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # AskDafa दफा: open Nepali tax-law AI
> L3: AskDafa answers everyday questions about Nepal's income tax, TDS, salary tax and VAT, and names the section of law b

## 星数曲线

```mermaid
xychart-beta
    title "koiralasumann/askdafa 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6f8180afc4a1` · [字段定义](../../DATASET.md)*
