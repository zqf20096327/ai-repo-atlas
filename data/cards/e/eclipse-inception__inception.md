# eclipse-inception/inception

⭐ 740 · Java · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/eclipse-inception/inception) · [官网](https://eclipse-inception.github.io) · 组织维护

**面向标注团队的多层文本语义标注与知识管理平台**

Eclipse INCEpTION 是一个语义标注平台：支持用户自定义标注方案，在同一文本上叠加实体、关系、共指、句法等多层标注，并对接 RDF/OWL/SKOS 知识库或远程 SPARQL 端点做实体链接。内置推荐器随标注进度在线训练给出建议，结合主动学习挑选低置信样例，建议需人工接受后才存储；支持多人标注裁决为黄金标准并计算标注一致性。提供桌面安装包与服务器部署两种形态，附带 REST API、webhook 和外部推荐器接入，导入纯文本/PDF/HTML/TEI，导出 UIMA CAS XMI/JSON 或 CoNLL-U。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多层标注（实体、关系、共指、句法、frames）可在浏览器中定义
- 推荐器在线学习并配合主动学习给出标注建议，人工接受后才写入
- 支持加载 RDF/OWL/OBO/SKOS/Turtle 或实时查询 SPARQL 端点
- 提供 REST API、webhook 与外部推荐器接入

## 适用场景

- 按自有本体构建标注语料库
- 多人协作标注并裁决为黄金标准
- 结合知识库做实体链接标注

## 场景标签

 · 领域:NLP 数据标注工具

## 证据(README 行号)

> L17: Build annotated text corpora with your own annotation scheme, ground them in your own ontology, and
> L27: - **Get suggestions that improve while you work.** Recommenders train on what you have annotated so
> L34: - **Drive it from your own code.** REST API, webhooks, and your own models as

## 星数曲线

```mermaid
xychart-beta
    title "eclipse-inception/inception 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-18"]
    y-axis "stars" 732 --> 741
    line [734, 733, 734, 735, 736, 737, 738, 739, 740, 740]
```

2026-11-19 734 → 2026-12-18 740（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `af5dbd0e1ed2` · [字段定义](../../DATASET.md)*
