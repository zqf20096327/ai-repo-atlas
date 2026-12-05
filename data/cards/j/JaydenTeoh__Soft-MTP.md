# JaydenTeoh/Soft-MTP

⭐ 111 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/JaydenTeoh/Soft-MTP) · [官网](https://arxiv.org/abs/2610.38331) · 个人维护

**面向语言模型研究者的 Soft-MTP 训练与投机解码复现代码库**

论文 Multi-Token Prediction Done Right 的官方代码库，实现 Soft-MTP 目标：通过 KL 梯度恢复技巧支持多头 token 预测训练与自投机解码。仓库提供数据获取脚本（FineWeb-Edu 预分词 token）、4 种模型规模的训练配置、torchrun 多卡训练入口、W&B 指标追踪与 lm-evaluation-harness 下游评测，以及投机解码指标（tok/fwd、acceptance、speedup）的评测脚本；预训练 checkpoint 发布在 Hugging Face，MTP 头可用于自投机解码。需 PyTorch 2.9+ 以使用 Muon 优化器，默认配置需约 120 GB 磁盘存放 token 数据。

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

- 提供 combined_mtp_loss() 单函数实现 NTP/MTP/Soft-MTP/direct_KL 四种训练目标
- 预训练 checkpoint（167M–1.2B）发布于 Hugging Face，MTP 头支持自投机解码
- 投机解码评测输出 tok/fwd、acceptance、wall-clock speedup 等指标
- 提供 KL 梯度恢复等价性的 pytest 数值验证

## 适用场景

- 复现论文中多 token 预测训练目标的对比实验
- 在自己训练的语言模型上应用 Soft-MTP 目标
- 评测多头草稿自投机解码的加速效果

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7:  Official codebase for Multi-Token Prediction Done Right
> L42: `combined_mtp_loss()` (in src/models/loss.py) is a single function covering all objectives.
> L107: To evaluate the speculative decoding performance of the models after training, use:

## 星数曲线

```mermaid
xychart-beta
    title "JaydenTeoh/Soft-MTP 星数(近 15 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 121
    line [4, 45, 66, 97, 99, 100, 101, 103, 104, 105, 108, 109, 110, 111, 111]
```

2026-10-31 4 → 2026-12-05 111（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a3df9967d544` · [字段定义](../../DATASET.md)*
