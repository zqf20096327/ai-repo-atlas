# nicolay-r/ARElight

⭐ 39 · Jupyter Notebook · MIT · 推送 2026-12-20 · [GitHub](https://github.com/nicolay-r/ARElight) · [官网](https://link.springer.com/chapter/10.1007/978-3-031-56069-9_23) · 个人维护

**面向研究者的实体间情感态度抽取与细粒度展示工具**

基于 AREkit 的文本实体情感态度抽取应用：通过 NER 模型识别实体，用深度学习或 LLM 推断实体间情感态度，输出 TSV 结果并支持 brat 风格的细粒度展示。提供 Python API 与 CLI 两条使用路径，支持采样框架、句子切分（nltk 英/俄语）、NER 框架（DeepPavlov/Transformers）、可选翻译（googletrans）与 Replicate 推理后端等参数配置。作者为 ECIR-2024 demo 论文作者，提供 Colab 演示与 GUI server（独立仓库 ARElight-server）。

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

- API 与 CLI 双入口，iter_opinions 接收内存文本行进行态度推断
- NER 框架可选 DeepPavlov 或 Transformers 模型
- 支持 googletrans 翻译后端与 bulk-chain LLM 关系分类
- 提供 Colab 演示与独立 GUI server 仓库

## 适用场景

- 从大规模文档集合中抽取命名实体间的情感态度
- 分析英文新闻/文本中实体间关系倾向
- 配合 brat 类标注查看细粒度态度结果

## 场景标签

`科研工具` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: ARElight is an application for a granular view onto sentiments between mentioned named entities
> L48: Infer sentiment attitudes from a text file **in English**:
> L79:  * `deeppavlov` -- [[DeepPavlov]](https://docs.deeppavlov.ai/en/master/features/models/NER.html#6.-Models-list) lis

## 星数曲线

```mermaid
xychart-beta
    title "nicolay-r/ARElight 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-23 39 → 2026-12-22 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `46a08fde1753` · [字段定义](../../DATASET.md)*
