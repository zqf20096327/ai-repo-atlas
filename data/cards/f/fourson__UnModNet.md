# fourson/UnModNet

⭐ 10 · Python · 推送 2026-12-31 · [GitHub](https://github.com/fourson/UnModNet) · 个人维护

**科研工具：将 8-bit modulo 图像展开为 12-bit HDR 图像**

NeurIPS 2020 论文 UnModNet 的官方代码实现：将 modulo 图像解缠问题重构为一系列二值标注问题，通过 modulo edge-aware 模型迭代估计 rollover mask 完成解缠，从 8-bit modulo 图像生成 12-bit HDR 图像，用 GPU 加速运行。提供 RGB 与灰度两阶段预训练 checkpoint（OneDrive 下载）、推理脚本与训练流程（数据集生成、配置、训练命令）。要求 Linux、NVIDIA GPU 与 CUDA cuDNN、Python ≥3.7 与 PyTorch ≥1.1.0，面向从事 HDR 成像研究的科研人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 8-bit modulo 图像生成 12-bit HDR 图像
- 支持 RGB 与灰度 modulo 图像两种推理模式
- 提供预训练 checkpoint 与完整训练流程（数据集生成/边缘图生成/训练）
- GPU 加速的推理速度

## 适用场景

- 对 modulo 相机拍摄的图像做 HDR 展开
- 在自己的 HDR 图像数据上重新训练模型
- 复现 NeurIPS 2020 论文实验结果

## 场景标签

`科研工具` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L9: A conventional camera often suffers from over- or under-exposure when recording a real-world scene with a very high 
> L10: ## Prerequisites

## 星数曲线

```mermaid
xychart-beta
    title "fourson/UnModNet 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f99245f7a6bc` · [字段定义](../../DATASET.md)*
