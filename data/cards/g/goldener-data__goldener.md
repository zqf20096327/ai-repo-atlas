# goldener-data/goldener

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/goldener-data/goldener) · [官网](https://www.goldener.ai/) · 组织维护

**面向 AI 全生命周期的数据中心编排 Python 库**

开源 Python 库（Apache 2 许可），基于预训练/基础模型的嵌入表示，对 AI 流水线各阶段的数据进行编排：未标注数据中最具代表性子集的采样、新样本相对参考集的新颖性打分、训练/验证集划分、聚类辅助制定标注规范、分布漂移检测（MMD 检验）、训练期批次均衡采样、课程式引入非典型样本、按嵌入密度加权样本，以及基于相似样本的标签预测建议。设计上模态无关（文本/图像/视频/表格），支持渐进式批处理、任务分布式执行与流水线序列化；依赖 PyTorch、numpy、scikit-learn 等常规库，Windows 上默认选择工具 Coreax 不可用需替换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以嵌入表示为核心，覆盖标注采样、划分、训练均衡到部署监控的全生命周期
- 模态无关：支持文本、图像、视频、表格及多模态数据
- 渐进式批处理与分布式执行，已计算结果可复用
- MMD 置换检验对比数据群体分布以检测漂移

## 适用场景

- 从大量未标注数据中挑选最具代表性的子集优先标注
- 检测生产数据相对训练集的分布漂移
- 在训练中均衡批次构成或按课程逐步引入难样本
- 对已标注数据划分保证任务多样性的训练/验证集

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L21: Goldener is an **open-source Python library** (Apache 2 licence) designed to manage the **orchestration
> L33: Goldener applies data-centric processes/algorithms on these representations to make the **right data**
> L58: - **Standard dependencies**: Goldener is built on standard dependencies (PyTorch, numpy, scikit-learn, etc.) to ens

## 星数曲线

```mermaid
xychart-beta
    title "goldener-data/goldener 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-26 19 → 2026-12-25 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `61228814fe0f` · [字段定义](../../DATASET.md)*
