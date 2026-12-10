# amonzoda-m/Chinese-document-qa

⭐ 17 · Python · 推送 2026-11-27 · [GitHub](https://github.com/amonzoda-m/Chinese-document-qa) · 个人维护 · 中文 README

**本地 Qwen 中文文档问答管道：检索、引用校验与评估**

面向中文 Python 教学材料的小型本地 RAG 问答项目：用 jieba 分词后按 token 重叠加人工查询扩展规则排序段落，将 top 段落与原问题经 Ollama 发送给本地 Qwen 模型，要求输出引用与证据不足时的标准拒答语句，并校验引用 ID 是否存在于上下文。附检索评估脚本（Hit@1/2/3）、答案生成与已保存结果汇总，语料仅 5 篇 15 段，不训练模型，检索器为词法基线，无嵌入与向量库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词法检索基线：jieba 分词 + token 重叠排序 + 两条人工查询扩展规则
- 引用 ID 存在性校验与标准拒答短语检测
- evaluate.py 支持纯检索评估（无模型调用）与答案生成两种模式
- 附带作者本地运行的已保存输出与错误分析文档 RESULTS.md

## 适用场景

- 学习检索到答案完整管道的搭建与评估流程
- 在本地通过 Ollama 对中文文档做带引用校验的问答
- 复现小型语料上的检索 Hit@k 与拒答指标统计

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: A small, local retrieval-augmented question-answering project for Chinese Python learning materials. It retrieves la
> L12: - Sends the top passage and the original question to a local Qwen model through Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "amonzoda-m/Chinese-document-qa 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-10"]
    y-axis "stars" 7 --> 18
    line [8, 17, 17]
```

2026-11-29 8 → 2026-12-10 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c3ac032e8b6c` · [字段定义](../../DATASET.md)*
