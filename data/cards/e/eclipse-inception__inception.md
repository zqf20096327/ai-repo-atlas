# eclipse-inception/inception

⭐ 740 · Java · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/eclipse-inception/inception) · [官网](https://eclipse-inception.github.io) · 组织维护

**面向标注团队的语义文本标注平台与知识管理工具**

Eclipse INCEpTION 是一个多层文本标注平台：支持按自定义标注体系对实体、关系、共指、句法、框架等层进行标注，并将语料关联到本体与知识库（可加载 RDF/OWL/OBO/SKOS 或查询远程 SPARQL 端点）。内置推荐器随标注进度在线训练并给出建议，结合主动学习挑选待标注样例；支持多人标注金标准整合与一致性度量。提供桌面安装包与服务器部署两种形态，附 REST API 与 webhooks，导入纯文本/PDF/HTML/TEI，导出 UIMA CAS XMI/JSON 与 CoNLL-U。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推荐器在已标注数据上训练并随工作改进，主动学习挑选低置信样例
- 支持对本体/知识库标注：RDF、OWL、OBO、SKOS 加载或远程 SPARQL 端点，含 Wikidata、SNOMED CT、Gene Ontology 等预置 profile
- REST API、webhooks 与外部推荐器接入
- 导入 plain text/PDF/HTML/TEI，导出 UIMA CAS XMI/JSON、CoNLL-U

## 适用场景

- 为 NLP 模型训练构建多层标注语料库
- 多人协同标注并整合金标准、计算标注一致性
- 在自有本体或远程知识库上做实体链接与标注

## 场景标签

 · 领域:NLP 数据标注/知识管理

## 证据(README 行号)

> L17: Build annotated text corpora with your own annotation scheme, ground them in your own ontology, and
> L27: - **Get suggestions that improve while you work.** Recommenders train on what you have annotated so
> L32: - **Runs where you need it to run.** A desktop installer for one person, or a server deployment for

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6b82030f1e97` · [字段定义](../../DATASET.md)*
