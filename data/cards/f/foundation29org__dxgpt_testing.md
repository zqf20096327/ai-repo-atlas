# foundation29org/dxgpt_testing

⭐ 12 · Jupyter Notebook · MIT · 推送 2026-12-22 · [GitHub](https://github.com/foundation29org/dxgpt_testing) · 组织维护

**针对常见与罕见疾病的 DxGPT 多模型诊断评测集**

Foundation29 维护的 DxGPT 评测仓库：用合成与真实数据集评估多个闭源与开源模型在疾病诊断中的表现，评测对象覆盖 GPT-4o、Claude 3/3.5、Llama 2/3、Mistral、Cohere Command R+ 等。仓库以 CSV 文件形式发布各模型的评分与诊断输出，采用结构化文件命名规则标识数据集、版本、模型与提示词变体；提供 Colab 打开的对比仪表盘 notebook，并附首篇 preprint 链接。注明 DxGPT 定位为医生决策支持工具而非诊断替代品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 发布多模型诊断评测的评分与诊断 CSV 数据文件
- 结构化文件命名：数据集/版本/模型/提示词修饰符
- 提供 Colab notebook 汇总对比各模型 P1/P5 指标
- 附首篇 preprint《Assessing DxGPT》

## 适用场景

- 查阅不同 LLM 在常见与罕见疾病诊断上的评测数据
- 复用其评测数据集与文件规范开展医学 LLM 评估
- 了解 DxGPT 工具的当前进展与验证计划

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L5: Welcome to our repository dedicated to the evaluation of DxGPT across various AI models, both for common and rare di
> L7: This project aims to explore the capabilities and limitations of different AI models in diagnosing diseases through 
> L42: 1. **Evaluation data prefix**: All files related to model evaluation scores begin with `scores_`. This prefix is a 

## 星数曲线

```mermaid
xychart-beta
    title "foundation29org/dxgpt_testing 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-21 12 → 2026-12-25 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4cc6b82cd71d` · [字段定义](../../DATASET.md)*
