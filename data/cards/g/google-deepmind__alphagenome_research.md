# google-deepmind/alphagenome_research

⭐ 943 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/google-deepmind/alphagenome_research) · 组织维护

**AlphaGenome 基因组模型的研究代码，供科研人员预测变异效应**

DeepMind 发布的 AlphaGenome DNA 序列模型研究代码：包含 JAX 实现的模型、带变异打分器的 AlphaGenome API、TFRecords 训练数据加载器以及运行与评估用的 Colab 笔记本。模型读取最长 100 万碱基对的 DNA 序列，在单碱基分辨率上生成基因表达、剪接模式、染色质特征与接触图谱的预测。安装通过 git clone 加 pip 完成；官方建议使用 AlphaGenome API 以免配置专用硬件。运行预训练权重推荐至少 NVIDIA H100 GPU，训练推荐 TPU v3 及以上；权重需接受非商业条款后从 Kaggle 或 Hugging Face 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JAX 实现的 AlphaGenome 模型与配套变异打分器
- 读取最长 100 万碱基对 DNA 序列，输出单碱基分辨率多模态预测
- 提供 TFRecords 数据集加载器与 Colab 运行/评估笔记本
- 预训练权重经 Kaggle 或 Hugging Face 下载，需接受非商业条款

## 适用场景

- 预测调控区变异对基因表达和剪接的影响
- 分析 DNA 序列的染色质特征与接触图谱
- 用 Colab 笔记本运行模型并进行评估分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: AlphaGenome is a unified DNA sequence model designed to advance regulatory
> L21: - An implementation of the AlphaGenome model, written in
> L81: more intuitive set of functions for creating predictions, scoring variants,

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/alphagenome_research 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 919 --> 945
    line [921, 923, 926, 929, 930, 932, 933, 936, 939, 941, 942, 943, 943]
```

2026-11-13 921 → 2026-12-12 943（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `443a93543644` · [字段定义](../../DATASET.md)*
