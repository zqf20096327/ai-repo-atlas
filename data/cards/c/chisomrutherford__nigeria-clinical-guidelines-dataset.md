# chisomrutherford/nigeria-clinical-guidelines-dataset

⭐ 22 · CC-BY-4.0 · 推送 2026-12-28 · [GitHub](https://github.com/chisomrutherford/nigeria-clinical-guidelines-dataset) · [官网](https://huggingface.co/datasets/chisomrutherford/nigeria-clinical-guidelines-dataset) · 个人维护

**尼日利亚临床指南的 270 条结构化 JSON 数据集**

将尼日利亚联邦卫生部发布的 NSTG 2022 指南转换为统一 schema 的 JSON 数据集，每条临床状况单独成文件，字段覆盖临床特征、检查、治疗方案、鉴别诊断、并发症与预防。生产流程为临床医生监督的多阶段管线：OCR 提取、人工整理、GPT-4o 结构化并经 Pydantic 校验，抽样 40 条文件做保真度核对。适用于临床 AI 评测、决策支持后端与医学教育工具，数据以 CC BY 4.0 许可发布，并托管于 Hugging Face。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 270 条临床状况，统一 schema，逐条独立 JSON 文件
- 临床医生监督的 OCR→人工整理→LLM 结构化→抽样校验管线
- 同步发布于 Hugging Face，CC BY 4.0 许可

## 适用场景

- 为临床推理与治疗方案规划任务构建评测基准
- 作为决策支持或离线参考应用的后端数据源
- 制作医学教育用抽认卡与测验工具
- 开展指南内容比较或 NLP 基准研究

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A machine-readable JSON dataset of 270 clinical conditions extracted and structured from the **Nigeria Standard Trea
> L68: - **Clinical AI/ML**: Structured ground truth for evaluating models on clinical reasoning tasks, differential diagn

## 星数曲线

```mermaid
xychart-beta
    title "chisomrutherford/nigeria-clinical-guidelines-dataset 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-12-31 22 → 2027-01-01 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d0e903f58774` · [字段定义](../../DATASET.md)*
