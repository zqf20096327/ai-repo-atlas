# olivia3395/TESS

⭐ 25 · Python · 推送 2026-12-24 · [GitHub](https://github.com/olivia3395/TESS) · 个人维护

**面向研究者的文本辅助时间序列预测模型（ICML 2026 论文代码）**

TESS 是论文《From Text to Forecasts》的官方实现，将新闻、天气等外部事件文本转化为 4 类时间语义基元（分布偏移、波动、形态、滞后与衰减），经置信度感知门控网络过滤后作为前缀 token 输入 PatchTST 预测器。基元抽取由冻结的 Qwen3-8B 通过 OpenAI 兼容 API 完成，训练采用教师-学生蒸馏，提供脚本复现金融与通用数据集上的结果，四数据集的基元推理结果已预置于 data_cache/。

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

- LLM 将文本抽取为 4 类可数值验证的时间语义基元
- 置信度感知门控网络抑制不可靠抽取
- 基元嵌入作为前缀 token 参与预测器每层注意力
- 教师-学生蒸馏训练，含硬/软蒸馏两种变体

## 适用场景

- 复现论文中金融与通用数据集的时间序列预测实验
- 在事件驱动的非平稳数据上训练带文本信号的预测模型
- 基于 Qwen3-8B API 重跑文本到基元的推理流程

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L40: An LLM distills text into 4 temporal primitives.
> L63: **③ Primitives → Forecast** &nbsp;—&nbsp; Gated primitive embeddings are prepended as **semantic prefix tokens** al
> L99: To reproduce the inference pipeline from scratch, TESS uses **Qwen3-8B** via an OpenAI-compatible API. Fill in your

## 星数曲线

```mermaid
xychart-beta
    title "olivia3395/TESS 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 26
    line [15, 16, 22, 23, 24, 25, 25]
```

2026-12-10 15 → 2026-12-25 25（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `318519cc7e03` · [字段定义](../../DATASET.md)*
