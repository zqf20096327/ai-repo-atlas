# Passion4ever/SiamProm

⭐ 30 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Passion4ever/SiamProm) · [官网](https://doi.org/10.1093/bib/bbae193) · 个人维护

**给生物科研者识别蓝藻启动子的孪生网络预测工具**

基于孪生网络对比学习的蓝藻启动子识别工具：输入 81 bp 序列，经 3-mer 拆分与三个并行编码器压缩为单一表示，输出 promoter/non-promoter 判定与置信度。负样本生成默认采用论文的 phantom sampling，另含随机生成、CDS 采样与部分替换三种对比方案；共享权重网络配合对比损失与交叉熵损失训练。发布 Nostoc sp. PCC 7120 数据集上训练的 checkpoint，提供 Colab 免安装运行与本地 conda 环境。输入限定 81 bp 且仅含 A/T/C/G。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于共享权重孪生网络的对比学习架构，对比损失与交叉熵损失联合训练
- 三种并行视图读取同一 81 bp 序列：成对关系、上下游上下文与局部邻域
- 四种负样本生成策略（phantom/random/cds/partial），phantom 为论文默认
- Colab notebook 免安装即可对粘贴或上传的序列做预测

## 适用场景

- 对 81 bp 蓝藻 DNA 序列预测是否为启动子
- 比较不同非启动子样本生成策略对训练的影响
- 在免费 Colab GPU 上快速验证模型输出

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: SiamProm reading an 81 bp sequence: 3-mers, embedding, three parallel encoders, one representation, promoter call
> L33: python predict.py --checkpoint weights/siamprom_phantom.pth --fasta data/example.fasta --output results.csv

## 星数曲线

```mermaid
xychart-beta
    title "Passion4ever/SiamProm 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-27 30 → 2026-12-26 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `94701dc4d65b` · [字段定义](../../DATASET.md)*
