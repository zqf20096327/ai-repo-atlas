# HKU-BAL/ClairS-TO

⭐ 102 · Python · BSD-3-Clause · 推送 2026-11-16 · [GitHub](https://github.com/HKU-BAL/ClairS-TO) · 组织维护 · 中文 README

**面向肿瘤无配对样本的长读长体细胞变异深度学习检测工具**

Clair 系列（Clair3/ClairS 的姊妹工具）中的肿瘤-only 体细胞小变异检测工具，不依赖配对正常样本，通过 AFF/NEG 两个对立任务训练的神经网络集成计算后验概率，再经硬过滤、多组 PoN 标记与基于肿瘤纯度和拷贝数的统计分离模块输出发型变异结果。支持 ONT、PacBio HiFi Revio 与 Illumina 三类平台的多套预训练模型，提供 SS/SSRS 自定义训练工作流，发表于 Nature Communications 并有 bioRxiv 预印本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AFF/NEG 双网络集成计算变异候选的体细胞后验概率
- 支持 ONT、PacBio Revio、Illumina 多平台预训练模型（ss/ssrs）
- 9 项硬过滤 + 多 PoN 标记 + 基于肿瘤纯度/CNA 的 verdict 模块
- 提供 SS 与 SSRS 模型训练工作流文档

## 适用场景

- 没有配对正常样本时对肿瘤长读长测序数据做体细胞 SNV/Indel 检测
- 对不同测序平台（ONT/Dorado、PacBio Revio、Illumina）选择对应预训练模型做变异检测
- 用自有真实肿瘤样本训练定制化 ssrs 模型
- 结合 PoN 与拷贝数谱区分体细胞与胚系变异

## 场景标签

 · 领域:生物信息学/基因组变异检测

## 证据(README 行号)

> L12: ClairS-TO (Somatic Tumor-Only) is a tool in the Clair series to support long-read tumor-only somatic small variant 
> L16: In ClairS-TO, we use an ensemble of two disparate neural networks that were trained from the same samples but for t

## 星数曲线

```mermaid
xychart-beta
    title "HKU-BAL/ClairS-TO 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 99 --> 103
    line [100, 101, 102, 102]
```

2026-12-02 100 → 2027-01-01 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `35bbd106d841` · [字段定义](../../DATASET.md)*
