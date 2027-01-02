# Mohammed-Darrige/all-in-the-mask-tr

⭐ 4 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Mohammed-Darrige/all-in-the-mask-tr) · 个人维护

**土耳其语立场检测 [MASK] 方法的论文复现与消融实验**

对 arXiv:2502.03793 提出的 Answer Token Prediction (ATP) 方法在土耳其语立场检测任务上的复现与消融研究。在 ModernBERT-TR、TabiBERT、BERTurk 三个编码器上，从 k=16 到全量数据微调，对比经典 [CLS] 与 [MASK] 两种输出头，并在 Wiki-Stance-TR 与 PoliStance-TR 两个数据集上以 3/5 个随机种子报告 Macro-F1；含数据泄漏检查、分词器单元测试与公平基线协议。最优权重发布于 Hugging Face。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复现并消融 ATP [MASK] 方法，覆盖 3 个土耳其语编码器骨干
- 少样本（k=16..256）到全量数据的学习曲线实验
- 训练-测试去重、5 折主题分组验证与 71% 未见主题测试
- 冠军权重发布于 Hugging Face 并验证测试对等

## 适用场景

- 复现或验证 [MASK] ATP 方法在土耳其语上的表现
- 检索土耳其语立场检测的训练脚本与实验协议
- 下载已发布的立场检测微调模型权重

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: Clavié, Cooper ve Warner (2025) tarafından yayımlanan [**It's All in The [MASK]**](https://arxiv.org/abs/2502.03793
> L15: Orijinal makale 20 milyon İngilizce örnekle talimat ön-eğitimi yapmıştı. Burada Türkçe için 20M'luk bir küme olmada
> L81: - **Adil tabanlar:** Klasik `[CLS]` için ayrı öğrenme oranı taraması (`scripts/run_lr_sweep.py`), TF-IDF ve donmuş 

## 星数曲线

```mermaid
xychart-beta
    title "Mohammed-Darrige/all-in-the-mask-tr 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `945a03fd5938` · [字段定义](../../DATASET.md)*
