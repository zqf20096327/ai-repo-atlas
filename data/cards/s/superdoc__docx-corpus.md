# superdoc/docx-corpus

⭐ 73 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/superdoc/docx-corpus) · [官网](https://docxcorp.us) · 组织维护

**面向开发者的 500 万+ 分类 docx 公开语料库**

由 SuperDoc 构建的公开 Word 文档语料集，文件来自公共网络，提供 API 清单、Hugging Face 数据集与提取文本三种获取途径；按类别（如 legal）与语言组织，附 taxonomy.json 类别定义与 METHODOLOGY.md 方法说明，并包含采集/校验/文本提取流水线源码（RUNNING.md 本地运行指南）。无 key 时每 IP 每 UTC 日限 100 次请求，免费 key 30 天内限 10 万文件；提供纠错入口与 takedown 流程。代码 MIT，数据 ODC-BY 1.0。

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

- 5M+ 来自公共网络的真实 Word 文档，附类别与语言标签
- API 清单 + Hugging Face 数据集两种公开获取途径
- 附采集与文本提取流水线源码，可本地运行
- taxonomy.json 类别体系与 METHODOLOGY.md 方法文档

## 适用场景

- 为文档转换工具（如 DOCX 转 PDF）构建评测基准
- 为 NLP/基础模型训练管线补充英文文本数据
- 为 computer-use agent 任务提供文档数据源

## 场景标签

 · 领域:自然语言处理/数据集

## 证据(README 行号)

> L5:  5M+ real Word documents from the public web, free to download.
> L38: METHODOLOGY.md says where the files come from, how they are checked, how text is extracted, how categories are assi

## 星数曲线

```mermaid
xychart-beta
    title "superdoc/docx-corpus 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2027-01-02"]
    y-axis "stars" 70 --> 74
    line [72, 73, 71, 72, 73, 73]
```

2026-12-03 72 → 2027-01-02 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2c55edb3d3d0` · [字段定义](../../DATASET.md)*
