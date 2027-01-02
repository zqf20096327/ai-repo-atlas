# Lankshdj/Loop

⭐ 5 · Python · 推送 2026-12-31 · [GitHub](https://github.com/Lankshdj/Loop) · [官网](https://lankshdj.github.io/Loop/) · 组织维护 · 中文 README

**研究论文配套代码：研究循环是否缩短推理 LLM 的思维链长度**

论文《Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?》的官方代码库，复现受控长 CoT SFT 实验：覆盖 6 个开源权重基座模型（16 个微调模型与 4 个零样本循环基座）、6 个推理基准、每模型 8,720 条轨迹，用于区分参数复用与逐 token 计算缩放。提供模型转换、数据准备、训练、评估、math-verify 评分与统计分析（复现论文表格）的完整代码，16 个 SFT 检查点以 BF16 safetensors 发布在 Hugging Face Collection。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个受控长 CoT SFT 检查点发布于 Hugging Face Collection（BF16 safetensors）
- 两种循环化方法：Unrolling（展开）与 Retrofitting（改造）
- 完整流水线：数据过滤/切分、训练启动器、统一评估与 math-verify 评分
- 统计分析脚本复现论文 Tables 1–2 与 5–10（配对 bootstrap 检验）

## 适用场景

- 复现论文中循环 transformer 与长 CoT 长度的对比实验
- 在自己的基座模型上执行受控 SFT 与六基准评估
- 研究参数复用与逐 token 计算缩放对推理行为的影响

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Official code repository for **Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?**.
> L9: We conduct a controlled long-CoT supervised fine-tuning (SFT) study across six open-weight base models (16 fine-tune

## 星数曲线

```mermaid
xychart-beta
    title "Lankshdj/Loop 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2027-01-01 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f690c8c4aa18` · [字段定义](../../DATASET.md)*
