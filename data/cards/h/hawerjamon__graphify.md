# hawerjamon/graphify

⭐ 208 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/hawerjamon/graphify) · [官网](https://hawerjamon.github.io/graphify/) · 个人维护

**把代码库与文档转成可查询知识图谱的工具**

graphify 读取代码、PDF、markdown、截图、图表甚至白板照片，将其转换为知识图谱，输出概念、关系及关联结构。可作为编码 agent 内的 skill 运行，也可作为 CLI 使用，导出 JSON、Graphviz 或 Mermaid 格式。多模态抽取环节需要模型支持，其余构建不一定依赖模型。以 git clone 源码方式获取，通过 python -m 方式运行构建命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取代码/PDF/markdown/截图/图表/白板照片等多类输入
- 输出知识图谱：概念、关系及之间的链接
- 可作为编码 agent 内的 skill 运行，或作为 CLI 使用
- 支持导出 JSON、Graphviz、Mermaid 三种格式

## 适用场景

- 把现有代码库的结构梳理成可查询的知识图谱
- 将项目文档与设计图合并成一份概念关系图
- 在编码 agent 中以 skill 形式分析代码库

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L18: graphify reads whatever you drop in — code, PDFs, markdown, screenshots, diagrams, even a photo of a whiteboard — a
> L35: **Does it need a model?** — Only for the multimodal extraction pass.

## 星数曲线

```mermaid
xychart-beta
    title "hawerjamon/graphify 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 228
    line [13, 209, 208, 208]
```

2026-12-28 13 → 2027-01-01 208（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `877eb2e1e58f` · [字段定义](../../DATASET.md)*
