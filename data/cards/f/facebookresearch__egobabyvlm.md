# facebookresearch/egobabyvlm

⭐ 22 · Python · NOASSERTION · 推送 2026-11-06 · [GitHub](https://github.com/facebookresearch/egobabyvlm) · [官网](https://facebookresearch.github.io/egobabyvlm/) · 组织维护

**为研究者提供的婴儿视角视频跨模态 VLM 训练与基准评测套件**

Meta FAIR 发布的挑战赛基础设施，配套论文 Benchmarking Cross-Modal Learning from Naturalistic Egocentric Video Data。规则限定仅用 BabyView 2025.1 语料（约 863 小时儿童头戴相机视频）训练 VLM，在固定评测套件上与基线对比。仓库提供数据预处理（抽帧 + WhisperX 转录 + manifest）、6 个参考基线训练器（DINOv2、BERT/GPT-2、CLIP+、LLaVA、EgoVLP、Flamingo）与评测启动器，通过协议接口支持自定义架构接入，提交经 PR 进入排行榜。许可为 CC-BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅限 BabyView 2025.1 单一语料训练的挑战赛规则与固定三族评测套件
- 6 个参考基线训练器（CLIP+/LLaVA/EgoVLP/Flamingo 等）与数据预处理管线
- 通过 feature_extractor 协议接口接入任意自定义架构，评测启动器按配置分发
- 带可运行训练代码的提交被标记为 reproducible

## 适用场景

- 在婴儿视角自然数据上训练并评测跨模态 VLM
- 复现论文中的对比/生成基线实验
- 为新的训练语料生成同类基准

## 场景标签

`模型评测` `多模态` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L16: Challenge infrastructure accompanying the paper
> L103: The `apps/baselines/` trees ship the trainers we used in the paper,
> L124: **Plugging in an alternative architecture.** The eval launcher

## 星数曲线

```mermaid
xychart-beta
    title "facebookresearch/egobabyvlm 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-25"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-26 21 → 2026-12-25 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `af9f20d354f6` · [字段定义](../../DATASET.md)*
