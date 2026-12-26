# olivia3395/TESS

⭐ 25 · Python · 推送 2026-12-24 · [GitHub](https://github.com/olivia3395/TESS) · 组织维护

**面向研究者的文本辅助时间序列预测模型（ICML 2026 论文代码）**

TESS 是论文《From Text to Forecasts》的配套实现：用冻结 LLM 通过结构化提示从新闻等文本中抽取 4 类时间语义基元（分布偏移、波动、形态、滞后衰减），经置信度感知门控网络过滤后作为前缀 token 注入 PatchTST Transformer 预测器，端到端训练并提供教师-学生蒸馏流程。附四个数据集的基元推理缓存与训练脚本，模型使用 Qwen3-8B 的 OpenAI 兼容 API。面向复现论文结果的时间序列预测研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 将文本抽取为 4 类可数值验证的时间语义基元（TSP）
- 置信度感知门控网络基于 LLM 概率边缘抑制不可靠抽取
- 基元嵌入作为语义前缀 token 参与预测器各注意力层
- 提供 teacher-student 蒸馏（硬/软两种变体）训练流程

## 适用场景

- 结合新闻/事件文本改进金融数据集的时间序列预测
- 复现 ICML 2026 论文的实验结果
- 在多模态时间序列基准上评估文本-数值融合方法

## 场景标签

`金融量化` `多模态` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L36: An LLM distills text into 4 temporal primitives.
> L59: **③ Primitives → Forecast** &nbsp;—&nbsp; Gated primitive embeddings are prepended as **semantic prefix tokens** al
> L150:  ICML 2026 Oral

## 星数曲线

```mermaid
xychart-beta
    title "olivia3395/TESS 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 14 --> 26
    line [15, 16, 22, 23, 24, 25, 25]
```

2026-12-10 15 → 2026-12-26 25（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d983c3abca9e` · [字段定义](../../DATASET.md)*
