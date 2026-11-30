# lucidrains/alphagenome

⭐ 102 · Jupyter Notebook · MIT · 推送 2026-11-19 · [GitHub](https://github.com/lucidrains/alphagenome) · 个人维护

**DeepMind AlphaGenome 基因组注意力模型的 PyTorch 复现**

lucidrains 对 DeepMind AlphaGenome（统一 DNA 序列的调节变异效应预测模型）的 PyTorch 实现：提供 unet transformer 主干与多种输出头（含拼接/splicing 预测头、有机体嵌入与损失函数由贡献者补齐），架构与官方 JAX 实现对齐以支持预训练权重转换与 TFRecord 数据集。可从 HuggingFace 加载预训练权重（需 HF_TOKEN），训练支持 CPU 运行最小架构，附回归测试。README 声明官方代码已发布，项目由 Anshul Kundaje 实验室接续维护。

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

- AlphaGenome 的 PyTorch 实现，架构与官方 JAX 实现对齐
- 支持加载/转换官方 JAX 预训练权重与 TFRecord 数据集
- 提供多种输出头，含拼接预测头
- 最小架构（576,444 参数）可在 CPU 上运行训练

## 适用场景

- 在 PyTorch 生态中运行 AlphaGenome 做调节变异效应预测
- 加载官方预训练权重进行 DNA 序列相关研究
- 在无法直接使用 JAX 的环境中训练/评估该架构

## 场景标签

 · 领域:生命科学/深度学习

## 证据(README 行号)

> L5: Implementation of AlphaGenome, Deepmind's updated genomic attention model
> L15: - Xinming Tu for aligning the architecture with the official JAX implementation, enabling pretrained weight compati
> L43: The main unet transformer, without any heads

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/alphagenome 星数(近 3 点)"
    x-axis ["2026-10-28", "2026-11-22", "2026-11-30"]
    y-axis "stars" 100 --> 103
    line [101, 102, 102]
```

2026-10-28 101 → 2026-11-30 102（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6fd97f7de743` · [字段定义](../../DATASET.md)*
