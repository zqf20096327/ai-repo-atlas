# opendataloader-project/opendataloader-bench

⭐ 110 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/opendataloader-project/opendataloader-bench) · [官网](https://opendataloader.org) · 组织维护

**PDF 文档结构解析引擎的评测基准：帮助选择解析工具**

面向 RAG 与文档处理场景的开源基准，评估多款 PDF 结构与版面解析引擎。测量三项指标：阅读顺序相似度（NID）、表格结构保真度（TEDS）、标题层级相似度（MHS），均基于树编辑距离算法归一化到 [0,1]。提供完整结果对比表、图表与各引擎的 evaluation.json 明细。评测管线模块化，可自行添加引擎、语料或指标；通过 git clone + uv 复现，AGPL/GPL 与商业引擎的解析代码已从仓库移除，仅保留其结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 阅读顺序（NID）、表格（TEDS）、标题层级（MHS）三类结构化指标
- 13 个引擎的质量与速度对比结果及逐文档 JSON 明细
- 评测管线模块化，支持添加新引擎、语料与指标
- git clone + uv sync 复现完整评测流程

## 适用场景

- 为 RAG 管线挑选 PDF 解析引擎前查看评测数据
- 自己复现基准或接入新的解析引擎参与对比
- 用 ground-truth 标注评估自有文档解析方案的质量

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L7: This benchmark evaluates document structure and layout analysis engines to help you choose the right tool.
> L20: |Engine|Overall|Reading Order|Table|Heading|Speed (s/page)|License|
> L22: |**opendataloader [hybrid]**|**0.907**|**0.934**|**0.928**|0.821|0.463|Apache-2.0|

## 星数曲线

```mermaid
xychart-beta
    title "opendataloader-project/opendataloader-bench 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 108 --> 111
    line [109, 110, 110]
```

2026-12-13 109 → 2026-12-25 110（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e6053e00d8eb` · [字段定义](../../DATASET.md)*
