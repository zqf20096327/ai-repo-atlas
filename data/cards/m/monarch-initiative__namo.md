# monarch-initiative/namo

⭐ 18 · Python · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/monarch-initiative/namo) · [官网](https://monarch-initiative.github.io/namo/) · 组织维护

**面向毒理学与生物医学研究的模型系统本体与模式**

NAMO 是描述毒理学、药物发现与生物医学研究中使用的模型系统与方法的本体和模式，目标服务于动物使用替代、减少与改进。它以 LinkML 模式定义源文件，导出为本体以支持浏览与本体 API 调用，已发布至 BioPortal。仓库提供 mkdocs 文档站、示例数据、生成的 Python 数据模型与测试，开发者通过 just 命令运行器执行 gen-doc、gen-project 等预定义命令生成交付物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LinkML 模式源文件，生成 OWL/SHACL/JSON Schema 等项目文件
- 导出为本体并发布于 BioPortal，支持本体 API 调用
- 提供 mkdocs 文档网站与示例数据
- 基于 linkml-project-copier 模板，just 命令管理生成流程

## 适用场景

- 为毒理学与药物发现中的模型系统做语义化数据建模
- 通过 BioPortal 浏览本体或调用本体 API
- 作为基于 LinkML 构建领域本体的参考工程结构

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L7: NAMO describes the model systems and methods used in toxicology, drug discovery and
> L20: NAMO is a semantic data model with ontology-like elements. We export it as an ontology to facilitate browsing and o
> L32:  * schema/ -- LinkML schema

## 星数曲线

```mermaid
xychart-beta
    title "monarch-initiative/namo 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-24"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-25 17 → 2026-12-24 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8b2d7347c087` · [字段定义](../../DATASET.md)*
