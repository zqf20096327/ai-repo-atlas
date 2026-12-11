# ruanchaves/napolab

⭐ 71 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ruanchaves/napolab) · 个人维护

**葡萄牙语 LLM 评测数据集集合与排行榜**

Napolab 汇总多个葡萄牙语数据集（ASSIN、HateBR、FaQUAD-NLI 等 7 个），用于评测大语言模型，并提供 Hugging Face 上的排行榜与 LLM 格式数据（Prompt/Answer 字段）。收录遵循自然文本、可靠指标、公开链接、专家人工标注等准则，数据集另提供加泰罗尼亚语、英语、加利西亚语、西班牙语翻译。提供 Python 库以克隆安装并本地导出基准文件。HateBR 数据集仅限学术研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个葡萄牙语数据集，含 Prompt/Answer 字段的 LLM 评测格式
- Hugging Face 排行榜跟踪葡语模型表现
- 数据集附加泰罗尼亚语/英语/加利西亚语/西班牙语翻译（NLLB-200）
- 在 Hugging Face Hub 提供 BERT/mDeBERTa 等微调模型

## 适用场景

- 为葡语大语言模型寻找评测基准数据集
- 在本地复现 Napolab 基准并导出评测文件
- 查找在葡语数据集上微调过的开源模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: The **Napolab** is your go-to collection of Portuguese datasets for the evaluation of Large Language Models.
> L51: Napolab currently includes the following datasets:

## 星数曲线

```mermaid
xychart-beta
    title "ruanchaves/napolab 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-12-10 71 → 2026-12-11 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2686134c3472` · [字段定义](../../DATASET.md)*
