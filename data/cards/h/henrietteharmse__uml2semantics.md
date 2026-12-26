# henrietteharmse/uml2semantics

⭐ 20 · Scala · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/henrietteharmse/uml2semantics) · 个人维护

**把 UML 类图翻译为 OWL2 本体的 Java 命令行工具**

读取 TSV 文件或 UML 工具导出的 XMI 文件所描述的 UML 类图，生成 OWL2 本体与 SHACL shapes graph（Turtle 格式），支持类、属性/关联、枚举和泛型集的翻译；本体可配合推理器做一致性检查，shapes graph 用于校验数据。基于 Apache Jena 构建，以 jar 包形式发布，运行需 Java 17 或更新版本。README 自述项目处于早期开发阶段，功能尚不完整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 TSV 或 XMI（含 Enterprise Architect 导出）描述的类图
- 同时生成 OWL2 本体与 SHACL shapes graph
- 支持枚举翻译为 one-of 类与泛型集约束（sh:xone/sh:or/sh:not）
- 提供 CLI 参数控制全局不相交假设与枚举值生成

## 适用场景

- 把概念模型类图转成 OWL2 本体供推理器发现不一致
- 为类图生成 SHACL shapes 校验实例数据
- 从 Enterprise Architect 的 XMI 导出构建本体

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L1: `uml2semantics` is an application that allows you to translate a UML class diagram to an OWL 2 ontology. Translating
> L16: This tool assumes that the UML class diagrams are conceptual models and as such they contain no implementation rela
> L28: Java 17 or newer. Apache Jena 5, which uml2semantics builds on, requires Java 17.

## 星数曲线

```mermaid
xychart-beta
    title "henrietteharmse/uml2semantics 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8f7b4c82de8c` · [字段定义](../../DATASET.md)*
