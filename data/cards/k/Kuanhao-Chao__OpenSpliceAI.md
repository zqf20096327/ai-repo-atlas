# Kuanhao-Chao/OpenSpliceAI

⭐ 59 · Python · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Kuanhao-Chao/OpenSpliceAI) · [官网](https://khchao.com/OpenSpliceAI/) · 组织维护

**跨物种剪接位点深度学习预测工具，供基因组学研究者使用**

基于 PyTorch 重新实现并扩展 SpliceAI 的剪接位点预测框架，提供从数据预处理（FASTA/GFF/GTF 转 HDF5）、模型训练、迁移学习、模型校准到剪接位点预测与变异影响分析的完整命令行流程。内置人类（GRCh38/MANE）、小鼠、拟南芥、蜜蜂、斑马鱼等预训练模型，variant 子命令输出 delta 分数并识别隐匿剪接位点。通过 PyPI 与 Bioconda 安装，平台为 macOS/Linux，可在单 GPU 上运行全基因组预测。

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

- retrainable 残差 CNN 框架：create-data/train/transfer/calibrate/predict/variant 六个子命令
- 内置 GRCh38/MANE 人类模型及小鼠、拟南芥、蜜蜂、斑马鱼预训练模型
- variant 子命令计算 delta 分数并预测隐匿剪接位点
- 支持在单 GPU 上处理大基因组区域与全基因组预测

## 适用场景

- 基于最新人类注释做剪接位点预测
- 用迁移学习在非人物种上训练自己的剪接模型
- 评估 SNP/INDEL 遗传变异对剪接的影响并注释 VCF

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9:  OpenSpliceAI is an open‐source, efficient, and modular framework for splice site prediction. It is a reimplementati
> L37: Trains deep residual convolutional neural networks on the preprocessed datasets. OpenSpliceAI supports training fro
> L69:  OpenSpliceAI was developed by Kuan-Hao Chao, Alan Mao, and collaborators at Johns Hopkins University. For further 

## 星数曲线

```mermaid
xychart-beta
    title "Kuanhao-Chao/OpenSpliceAI 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-12-02", "2026-12-10", "2026-12-12"]
    y-axis "stars" 54 --> 60
    line [55, 56, 57, 58, 59, 59]
```

2026-11-13 55 → 2026-12-12 59（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0c8616b9513a` · [字段定义](../../DATASET.md)*
