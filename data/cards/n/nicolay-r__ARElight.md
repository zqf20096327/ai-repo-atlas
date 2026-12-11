# nicolay-r/ARElight

⭐ 39 · Jupyter Notebook · MIT · 推送 2026-11-30 · [GitHub](https://github.com/nicolay-r/ARElight) · [官网](https://link.springer.com/chapter/10.1007/978-3-031-56069-9_23) · 个人维护

**大规模文档中实体间情感态度的细粒度分析工具**

基于 AREkit 构建的应用，对文本中提及的命名实体之间的情感态度进行细粒度分析与可视化。支持通过 Python API 传入内存文本行调用 iter_opinions，也提供命令行入口读取文件推理。NER 识别支持 DeepPavlov 与 Transformers 两类框架的模型，可选接入 googletrans 做文本翻译，关系分类可通过 bulk-chain 框架调用 Replicate 等模型（默认 meta-llama-3-70b-instruct）。以 pip 从 GitHub 源码安装，配套 ECIR-2024 demo 论文与 GUI server 项目。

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

- API 与 CLI 两种调用方式，读取文本/CSV 文件进行推理
- NER 支持 DeepPavlov 与 Transformers 框架模型
- 关系分类可通过 bulk-chain 接入 LLM（默认 Replicate 的 meta-llama-3-70b-instruct）
- 支持 nltk 英/俄分句、PyMystem 词元化与 googletrans 翻译后端

## 适用场景

- 对大规模文档集合中命名实体间的情感态度进行批量推理
- 为英文文本生成实体间情感关系的表格结果
- 配合 ECIR-2024 demo 论文复现关系抽取实验

## 场景标签

 · 领域:自然语言处理/关系抽取

## 证据(README 行号)

> L11: ARElight is an application for a granular view onto sentiments between mentioned named entities
> L13: This repository is a part of the **ECIR-2024** demo paper:
> L79:  * `deeppavlov` -- [[DeepPavlov]](https://docs.deeppavlov.ai/en/master/features/models/NER.html#6.-Models-list) lis

## 星数曲线

```mermaid
xychart-beta
    title "nicolay-r/ARElight 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-12 39 → 2026-12-11 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `28fe533176a3` · [字段定义](../../DATASET.md)*
