# livingingroups/animal2vec

⭐ 35 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/livingingroups/animal2vec) · 组织维护

**面向生物声学稀疏事件音频的自监督 transformer 模型**

论文官方仓库，提供 animal2vec 模型代码与 MeerKAT 狐獴叫声标注数据集（1068 小时音频，其中 184 小时完成全量标注）的获取入口。模型先从无标注音频自监督预训练，再用少量标注数据微调，支持少样本场景。README 说明基于 fairseq 框架加载权重、用脚本把自有音频切分为 10 秒片段并生成 manifest、执行预训练/微调/推理命令；Python 3.10 存在模块冲突不可用，docker 镜像与 HuggingFace 权重仍在制作中。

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

- 自监督预训练 + 标注微调的两阶段训练方案，支持少样本学习
- 随附 MeerKAT 数据集：384,592 条 10 秒样本、毫秒级标注，托管于 Max Planck Edmond 仓库
- 提供数据准备脚本（音频切片与 manifest 生成）及预训练/微调/推理命令
- 模型权重为 fairseq checkpoint（.pt）格式

## 适用场景

- 对狐獴等动物叫声录音做事件检测预测
- 在标注稀缺的生物声学数据上做少样本分类
- 用自有音频数据预训练/微调 transformer 模型

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L13: Bioacoustic research, vital for understanding animal behavior, conservation, and ecology, faces a monumental challe
> L86: ### Use the finetuned animal2vec model to do inference on your own data

## 星数曲线

```mermaid
xychart-beta
    title "livingingroups/animal2vec 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-12", "2026-12-20"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-21 34 → 2026-12-20 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `50c9e97c9f04` · [字段定义](../../DATASET.md)*
