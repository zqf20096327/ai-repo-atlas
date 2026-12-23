# ruimalheiro/gradient-garden

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ruimalheiro/gradient-garden) · 个人维护

**面向 ML 研究者的模型训练与实验代码库**

把模型设计、数据准备、训练与评估整合在单一代码库中的机器学习研究项目，面向希望通过受控实验验证架构或训练目标的研究者。通过 YAML recipe 组织预训练、SFT 与 DPO 三个阶段，共享引擎处理梯度累积、分布式执行、精度与 checkpointing；支持 DDP/FSDP2 多卡多节点训练，提供数据准备、评估对比与文本生成脚本。要求 Python 3.11+，安装方式为源码 venv 加 requirements.txt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 recipe 驱动预训练、SFT 与 DPO 三个训练阶段
- DDP/FSDP2 分布式训练，torchrun 单机四卡示例
- 支持 CUDA GPU BF16 与 CPU fp32 调试路径
- checkpoint 对比评估输出 loss 与 perplexity JSON

## 适用场景

- 用自有 recipe 做语言模型预训练或微调实验
- 对比不同 checkpoint 的验证损失与困惑度
- 在多 GPU 节点上做分布式训练

## 场景标签

`模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Gradient Garden is an open source project for machine learning research. It brings together model design, data prepa
> L26: Each task would specify how to prepare data, build loaders and measure batch size. The shared engine would handle g
> L93: To resume training, pass the original recipe and a saved checkpoint. To train on four GPUs on one node with DDP, ru

## 星数曲线

```mermaid
xychart-beta
    title "ruimalheiro/gradient-garden 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-09", "2026-12-23"]
    y-axis "stars" 25 --> 28
    line [27, 26, 27, 27]
```

2026-11-24 27 → 2026-12-23 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `45179e3dd641` · [字段定义](../../DATASET.md)*
