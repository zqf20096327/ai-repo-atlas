# eclipse-inception/inception

⭐ 740 · Java · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/eclipse-inception/inception) · [官网](https://eclipse-inception.github.io) · 组织维护

**面向标注团队的语义文本标注平台，带机器学习建议**

Eclipse INCEpTION 是一个多层文本语义标注平台：用户可自定义标注方案与本体，对实体、关系、共指、句法等分层标注，知识库支持加载 RDF/OWL/OBO/SKOS 或查询远程 SPARQL 端点。核心机制是推荐器随标注进展在线训练并给出建议，结合主动学习挑选不确定样例询问标注者；支持多人标注仲裁为金标准、一致性度量、REST API 与外部自定义推荐模型接入。提供单机安装包与机构级服务器部署两种形态，Apache 2.0 开源。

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

- 推荐器随标注在线训练，主动学习挑选不确定样例
- 支持 RDF/OWL/OBO/SKOS 本体与远程 SPARQL 端点
- 多层标注（实体/关系/共指/句法）与多人金标准仲裁
- REST API 与外部模型作为推荐器接入

## 适用场景

- 团队协作构建带本体支撑的标注语料库
- 用主动学习减少人工标注的重复工作量
- 多人标注结果仲裁与一致性度量
- 对接 Wikidata、SNOMED CT 等知识库做实体链接

## 场景标签

 · 领域:NLP 数据标注/知识管理

## 证据(README 行号)

> L5:  Multi-layer text annotation with knowledge-base entity linking and machine-assisted suggestions.
> L28: - **Get suggestions that improve while you work.** Recommenders train on what you have annotated so
> L29:  far; active learning asks about the cases they are least sure of. Nothing is stored until you

## 星数曲线

```mermaid
xychart-beta
    title "eclipse-inception/inception 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-20", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14"]
    y-axis "stars" 731 --> 741
    line [732, 734, 733, 734, 735, 736, 737, 738, 739, 740, 740]
```

2026-11-15 732 → 2026-12-14 740（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `551ad1b2ab85` · [字段定义](../../DATASET.md)*
