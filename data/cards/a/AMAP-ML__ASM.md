# AMAP-ML/ASM

⭐ 67 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/AMAP-ML/ASM) · [官网](https://huggingface.co/papers/2612.34357) · 组织维护 · 中文 README

**面向大模型训练的 Muon 优化器步长调度实现**

ASM 在 Muon 优化器上用显式角度调度控制每个权重矩阵的相对步长（更新范数/权重范数），以 PyTorch 库与脚本形式提供：支持 transformer/视觉模型训练、五套训练配方、CUDA Graph 实现，并附验证脚本（仅需 Python 3.10+，CPU 可复现论文数字）。给出 GPT 127M/300M、170M、ResNet-50、ViT-S 等与 Muon 基线的 token/时间/指标对比数据。末段邀请用户分享在其他模型上的复现结果。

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

- 将相对步长 ‖ΔW‖F/‖W‖F=θ(t) 作为显式调度目标
- 参数路由：隐藏权重矩阵走 ASM，embedding/输出头/bias/归一化走 AdamW
- 提供五个训练配方与 CUDA Graph 实现（需单独 PyTorch 2.10 环境）
- 验证脚本读取发布 CSV，无需 PyTorch 安装或数据集

## 适用场景

- 给基于 Muon 的语言模型预训练加显式步长调度
- 复现论文中 GPT/CIFAR-100 的对比实验数字
- 在 ImageNet-100 上做自监督预训练优化器对比

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L21: ## Use ASM in PyTorch
> L78: A fixed update of norm 0.10 moves a matrix of norm 10 by 1%. When the weight norm doubles to 20, that same update m
> L107: |CIFAR-100|ResNet-50|Top-1 ↑|77.72%|**81.26%**|+3.54 pp|

## 星数曲线

```mermaid
xychart-beta
    title "AMAP-ML/ASM 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 64 --> 67
    line [65, 66, 66]
```

2026-12-30 65 → 2027-01-02 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `182670129828` · [字段定义](../../DATASET.md)*
