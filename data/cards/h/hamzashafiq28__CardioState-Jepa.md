# hamzashafiq28/CardioState-Jepa

⭐ 16 · Python · 推送 2026-12-02 · [GitHub](https://github.com/hamzashafiq28/CardioState-Jepa) · [官网](https://hamzashafiq28.github.io/projects/cardiostate-jepa/) · 个人维护

**面向心血管研究者的 ECG/PPG/PCG 多模态自监督基础模型**

CardioState-JEPA 是一个自监督多模态心脏基础模型：以延迟感知的联合嵌入预测架构（JEPA）在 ECG、PPG、PCG 三种生理波形上学习共享表征，采用两阶段训练（单模态预训练后跨模态对齐）以应对同步记录稀缺问题。仓库发布预训练的 ViT-B 共享编码器（约 360 MB checkpoint）、Hugging Face 权重及冻结线性探针评估代码，覆盖 25 个下游任务，输出 768 维池化表征。面向科研人员复现论文结果与提取心脏表征。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个共享 Transformer 编码器独立处理 ECG、PPG、PCG 三种模态
- 延迟感知跨模态预测与两阶段自监督训练
- 发布冻结编码器与 25 个下游任务的线性探针评估流程
- 提供 transformers 兼容接口（AutoModel.from_pretrained 加载）

## 适用场景

- 从可穿戴 PPG、12 导联 ECG 或心音信号提取心脏表征
- 复现论文中的 PPG/ECG/PCG 下游任务评估结果
- 在心脏信号分类与生理回归任务上做线性探针实验

## 场景标签

`科研工具` `模型训练` `多模态` · 领域:学习与行业

## 证据(README 行号)

> L5: **A self-supervised cardiac foundation model for ECG, PPG and PCG waveform representation learning.**
> L19: CardioState-JEPA learns a shared cardiac representation from electrocardiography (ECG), photoplethysmography (PPG),
> L60: This repository releases the **pretrained shared encoder** and a **linear-probe evaluation

## 星数曲线

```mermaid
xychart-beta
    title "hamzashafiq28/CardioState-Jepa 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-19", "2026-12-26", "2026-12-29"]
    y-axis "stars" 11 --> 17
    line [12, 13, 14, 15, 16, 16]
```

2026-11-30 12 → 2026-12-29 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4b680195619c` · [字段定义](../../DATASET.md)*
