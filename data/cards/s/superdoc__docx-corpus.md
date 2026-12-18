# superdoc/docx-corpus

⭐ 73 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/superdoc/docx-corpus) · [官网](https://docxcorp.us) · 组织维护

**110 万+ 经分类的公开网页 Word 文档语料库**

从公开网络采集的 110 万+ 真实 Word 文档数据集，按类型与语言分类组织，通过 API manifest 列出文件清单后下载；元数据、API 与 Hugging Face 数据集开放，无 key 时文件下载限制为每 IPv4/IPv6 /64 每日 100 次请求。语料被 48 个项目用于 DOCX 转 PDF 对比、文档生成评分、基础模型数据管线与 agent 任务数据源。数据处理管线源码以 TypeScript 编写，需 Bun 运行校验流程，并提供下架请求渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.1M+ 真实公开网页 Word 文档，分类后开放
- API manifest 按类型/语言筛选后下载文件
- 元数据与 Hugging Face 数据集开放，MIT 代码 + ODC-BY 1.0 数据双许可
- 提供文档下架请求与删除流程

## 适用场景

- 为文档处理工具（转 PDF/分页/比较）做基准评分
- 向基础模型训练数据管线添加真实 Word 文本
- 为文档类 agent 任务选取数据源

## 场景标签

 · 领域:数据集/NLP 语料

## 证据(README 行号)

> L5:  1.1M+ real Word documents from the public web, classified and open.
> L28: - Marin: adds English text from the corpus to its open foundation-model data pipeline.

## 星数曲线

```mermaid
xychart-beta
    title "superdoc/docx-corpus 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 70 --> 74
    line [71, 72, 73, 71, 72, 73, 73]
```

2026-11-19 71 → 2026-12-18 73（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d4ffe53a59ea` · [字段定义](../../DATASET.md)*
