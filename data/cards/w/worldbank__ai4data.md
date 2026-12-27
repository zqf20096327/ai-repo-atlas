# worldbank/ai4data

⭐ 17 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/worldbank/ai4data) · [官网](https://worldbank.github.io/ai4data/) · 组织维护

**给统计机构用 AI 生产与传播官方统计数据的方法和工具集**

世界银行发展数据小组 AI4Data 项目的软件、方法与指南合集，围绕两大支柱：AI 应用于发展数据的生产、管理与传播，以及为 AI 使用准备的数据。核心能力包括五 agent 元数据审查流水线、时间序列异常解释（带置信度与引用证据）、聊天答案中的数字核验（Proof-Carrying Numbers）、PDF 数据集提及抽取（GLiNER 零样本 NER）与语义搜索。以 PyPI/npm 包和端到端参考实现分发，元数据审查流水线需接入 OpenAI/Anthropic/Azure/Ollama 等提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五 agent 顺序元数据审查流水线，输出排序问题与修改建议
- 数字核验机制：模型输出的每个数字带 claim 标签并与权威记录比对
- 零样本数据集提及抽取，含变体归并与去重
- 浏览器端语义搜索包：HNSW、BM25、混合排序，Web Worker 运行

## 适用场景

- 审查与修复统计数据集的元质量问题
- 核验聊天机器人回答中引用的官方统计数字
- 从报告 PDF 中批量抽取所用数据集并统计使用情况
- 为统计机构评估 AI 就绪度（十二维度、四级成熟度）

## 场景标签

`语义搜索` `文档解析` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L64:  Metadata review by five agents. Input: one metadata record. Output: ranked issues with suggested corrections, for 
> L90:  Number verification in a chatbot answer. Each number carries a tag with its source record; the application compare
> L102:  Dataset mentions in documents. Zero-shot named-entity recognition finds the datasets used in a report or paper, i

## 星数曲线

```mermaid
xychart-beta
    title "worldbank/ai4data 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-19", "2026-12-25", "2026-12-27"]
    y-axis "stars" 14 --> 18
    line [16, 15, 16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `34b2fde50f84` · [字段定义](../../DATASET.md)*
