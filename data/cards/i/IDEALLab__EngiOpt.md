# IDEALLab/EngiOpt

⭐ 21 · Jupyter Notebook · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/IDEALLab/EngiOpt) · [官网](https://engibench.ethz.ch/) · 组织维护

**给工程设计问题（EngiBench）提供 ML 基线的算法库**

为工程设计问题提供机器学习与优化算法代码，覆盖逆向设计（GAN、Diffusion、VQGAN、PixelCNN++ 等生成模型）与代理模型两条路线；每个算法单文件实现并注册统一适配器，通过共享的 engiopt.evaluate 命令评估。权重与排行榜托管在 HuggingFace，训练日志用 WandB（可关闭且不影响结果）。评估需从源码安装 EngiBench；多数算法无发布权重，须自行训练后才能打分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个已注册算法：GAN/Diffusion/VQGAN/PixelCNN++ 等逆向设计生成器与 MLP 代理模型
- 单文件实现（CleanRL 风格）+ 共享 Generator 评估契约
- HuggingFace 托管权重与排行榜，行级含仓库/路径/内容哈希的可追溯记录
- 训练全程固定随机种子，支持严格确定性模式

## 适用场景

- 为工程设计的逆向设计问题训练生成模型并与其他基线对比
- 在 EngiBench 问题上跑代理模型做超参调优与优化
- 复现并审计公开排行榜上的模型得分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: This repository contains the code for optimization and machine learning algorithms for engineering design problems.
> L24: cgan_1d | Inverse Design | 1D | ✅ | GAN MLP
> L36: surrogate_model | Surrogate Model | 1D | ❌ | MLP

## 星数曲线

```mermaid
xychart-beta
    title "IDEALLab/EngiOpt 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-24 20 → 2026-12-23 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a08c1949ab47` · [字段定义](../../DATASET.md)*
