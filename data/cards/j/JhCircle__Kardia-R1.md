# JhCircle/Kardia-R1

⭐ 63 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/JhCircle/Kardia-R1) · [官网](https://arxiv.org/pdf/2512.01282) · 组织维护

**共情对话研究框架与 22K 对话数据集，供 LLM 情感支持研究使用**

Kardia-R1 是一个以推理为中心的共情对话框架，流程为用户理解→情感推理→安全支持性回复，采用 Rubric-as-Judge GRPO 强化学习训练，输出含四段结构化认知标记（understanding/reasoning/emotion/response）。配套发布 KardiaBench 数据集（22,080 条多轮共情对话、671 个用户画像），需在 HuggingFace 提交访问申请后加载。可基于 Qwen/Gemma 骨干运行，提供 Transformers 与 ms-swift 两种推理脚本，论文发表于 WWW 2026。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四段结构化认知输出：understanding/reasoning/emotion/response 标记段
- Rubric-as-Judge 可验证强化学习（相关性/共情/人设一致性/安全性/流畅性评分标准）
- KardiaBench：22,080 条多轮共情对话与 671 个用户画像（需 HuggingFace 访问申请）
- 提供 Transformers 与 ms-swift 两种推理路径

## 适用场景

- 研究共情对话与情感支持型 LLM 的训练方法
- 加载 KardiaBench 数据集开展情感计算实验
- 基于 Qwen/Gemma 骨干复现推理流程

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L47: > 🧠 **Kardia-R1** is a reasoning-centric empathetic dialogue framework that unifies
> L59: - **Rubric-as-Judge RL (Verifiable)**

## 星数曲线

```mermaid
xychart-beta
    title "JhCircle/Kardia-R1 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-09", "2026-12-25", "2026-12-26"]
    y-axis "stars" 59 --> 64
    line [60, 61, 62, 63, 63]
```

2026-11-27 60 → 2026-12-26 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3eb9a9e4fb26` · [字段定义](../../DATASET.md)*
