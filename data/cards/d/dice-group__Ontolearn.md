# dice-group/Ontolearn

⭐ 81 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dice-group/Ontolearn) · [官网](https://ontolearn-docs-dice-group.netlify.app/index.html) · 组织维护

**Python 库：从正反例学习 OWL 类表达式**

面向知识图谱与本体场景的监督学习库：给定正负 OWL 命名个体示例，学习满足逻辑蕴含约束的 OWL 类表达式。提供符号（CELOE/OCEL/TDL/ALCSAT/SPELL）、神经符号（Drill/EvoLearner）与深度学习（NCES/NCES2/ROCES/CLIP/NERO）共 13 种学习算法，基础安装仅含符号学习器，神经学习器需额外安装 torch 与 transformers。附带 ontolearn-webservice，通过 HTTP/JSON API 远程运行学习器，并给出 Family/Mutagenesis/Carcinogenesis 基准的 10 折交叉验证脚本与结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 13 种 OWL 类表达式学习算法，覆盖符号、神经符号与深度学习路线
- pip 安装默认含符号学习器，神经学习器通过 ontolearn[neural] 扩展
- ontolearn-webservice 暴露 HTTP/JSON API，支持本地知识库或远程 SPARQL 端点
- 提供 Family/Mutagenesis/Carcinogenesis 基准的交叉验证评测脚本

## 适用场景

- 在 OWL 本体上从正负个体示例归纳类定义
- 对知识图谱上的概念学习算法做基准评测与交叉验证
- 通过 Web 服务远程提交学习问题并取回类表达式与指标

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L14: *Ontolearn* is an open-source software library for learning owl class expressions at large scale.
> L21: To address this supervised learning problem, OntoLearn provides a diverse suite of learning algorithms,
> L87: The webservice exposes a lightweight HTTP/JSON API for running Ontolearn learners remotely.

## 星数曲线

```mermaid
xychart-beta
    title "dice-group/Ontolearn 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-24"]
    y-axis "stars" 79 --> 84
    line [80, 82, 83, 81, 81]
```

2026-11-25 80 → 2026-12-24 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `753649bc0e1f` · [字段定义](../../DATASET.md)*
