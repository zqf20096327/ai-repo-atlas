# Westlake-AI/SemiReward

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Westlake-AI/SemiReward) · [官网](https://arxiv.org/abs/2310.03013) · 组织维护 · 中文 README

**为半监督学习筛选高质量伪标签的奖励模型框架**

ICLR 2024 论文的官方实现，基于 USB 代码库构建：训练奖励模型为伪标签预测分数，过滤高质量样本后供主流 SSL 算法（FlexMatch、FreeMatch、SoftMatch 等）使用，以缓解自训练中的确认偏差；采用生成器模型与子采样策略两阶段在线训练，覆盖 CV/NLP/Audio 三种模态的 13 个 SSL 基准。安装需先配置 PyTorch 环境，可通过 pip、源码或 Docker 运行，默认训练配置使用 4 张 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预测奖励分数以评估并过滤高质量伪标签
- 可插拔接入主流 SSL 方法，覆盖分类与回归任务
- 三模态（CV/NLP/Audio）13 个 SSL 基准
- 基于 USB（semilearn）代码库实现

## 适用场景

- 为半监督训练过滤低质量伪标签
- 在 FlexMatch 等算法上加入奖励模型做对比实验
- 在图像、文本、音频基准上复现论文结果

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: Semi-supervised Reward framework (SemiReward) is designed to predict reward scores to evaluate and filter out high-
> L37: Semi-supervised learning (SSL) has witnessed great progress with various improvements in the self-training framewor
> L150: **Tips:** Semireward uses **4GPUs** for training by default. Also, for users in some areas of China, huggingface r

## 星数曲线

```mermaid
xychart-beta
    title "Westlake-AI/SemiReward 星数(近 2 点)"
    x-axis ["2026-10-18", "2026-11-07"]
    y-axis "stars" 74 --> 76
    line [75, 75]
```

2026-10-18 75 → 2026-11-07 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a4d55eec1fd9` · [字段定义](../../DATASET.md)*
