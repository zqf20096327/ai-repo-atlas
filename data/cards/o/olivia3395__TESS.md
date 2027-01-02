# olivia3395/TESS

⭐ 25 · Python · 推送 2026-12-24 · [GitHub](https://github.com/olivia3395/TESS) · 个人维护

**面向时序预测研究者的文本增强预测模型（ICML 2026 Oral）**

TESS 是一篇 ICML 2026 论文的开源实现，针对文本与数值时序融合的模态鸿沟问题：用冻结的 LLM（Qwen3-8B，经 OpenAI 兼容 API 调用）从新闻等文本中抽取 4 类时间语义基元，经置信度感知门控网络过滤后，作为前缀 token 注入 PatchTST 预测器，端到端训练。支持教师-学生蒸馏（硬/软两种变体），四个数据集的基元推理结果已随仓库提供，训练脚本按数据集组织。面向时序预测与多模态建模研究者，供复现论文结果与扩展实验。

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

- LLM 从文本抽取 4 类时间语义基元（分布/波动/形态/滞后衰减）
- 置信度感知门控网络抑制不可靠抽取
- 基元作为前缀 token 条件化 PatchTST 预测器
- 提供教师-学生蒸馏训练流程与四个数据集的预生成推理结果

## 适用场景

- 复现论文中金融等事件驱动数据集的预测实验
- 在自己的事件文本+时序数据上做预测研究
- 研究文本信号到数值预测的蒸馏机制

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L36: An LLM distills text into 4 temporal primitives.
> L44:  An LLM extracts temporal primitives via structured prompting · Confidence-aware gating filters unreliable signals 
> L59: **③ Primitives → Forecast** &nbsp;—&nbsp; Gated primitive embeddings are prepended as **semantic prefix tokens** al

## 星数曲线

```mermaid
xychart-beta
    title "olivia3395/TESS 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-24", "2027-01-02"]
    y-axis "stars" 14 --> 26
    line [15, 16, 22, 23, 24, 25, 25]
```

2026-12-10 15 → 2027-01-02 25（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cf79da25470c` · [字段定义](../../DATASET.md)*
