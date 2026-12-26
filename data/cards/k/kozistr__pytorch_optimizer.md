# kozistr/pytorch_optimizer

⭐ 437 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/kozistr/pytorch_optimizer) · [官网](https://pytorch-optimizers.readthedocs.io/en/latest/) · 个人维护

**PyTorch 开发者的 100+ 优化器/调度器/损失函数集合库**

面向 PyTorch 训练流程的优化工具包，将 100+ 优化器、10+ 学习率调度器与 10+ 损失函数收拢到统一 API 下，覆盖 AdaBelief、SAM、GaLore、LOMO 等研究变体，并逐条给出官方代码与论文链接。提供类直接调用、load_optimizer 按名加载、create_optimizer 构建三种用法，支持 torch.hub 加载与 compile=True 自动融合更新步骤，可选集成 bitsandbytes、q-galore-torch、torchao。要求 Python>=3.10、PyTorch>=2.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100+ 优化器、10+ 调度器、10+ 损失函数的统一 API
- get_supported_optimizers 支持通配符过滤组件
- compile=True 自动选择批量更新与算子融合路径
- Muon/MuonClip/AdaMuon 支持 FSDP2 跨 GPU/节点训练

## 适用场景

- 训练实验中快速替换尝试不同优化器而不重写样板代码
- 按论文名查找并复现最新优化算法实现
- 大模型微调时选用 GaLore/LOMO 等低显存优化方案

## 场景标签

 · 领域:机器学习/训练基础设施

## 证据(README 行号)

> L12: `pytorch-optimizer` is a production-focused optimization toolkit for PyTorch with **100+ optimizers**, **10+ learni
> L20: - Broad optimizer coverage, including many recent research variants.

## 星数曲线

```mermaid
xychart-beta
    title "kozistr/pytorch_optimizer 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-26"]
    y-axis "stars" 435 --> 438
    line [436, 437, 437]
```

2026-11-27 436 → 2026-12-26 437（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `eb659a51534f` · [字段定义](../../DATASET.md)*
