# Brainchip-Inc/brainchip_devhub

⭐ 12 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Brainchip-Inc/brainchip_devhub) · [官网](https://brainchip.com) · 组织维护

**在 Akida 神经形态芯片上训练与部署模型的示例与教程库**

BrainChip 官方仓库，提供在 Akida 神经形态处理器上开发 AI 模型的可运行资源，覆盖训练、量化转换、评估、部署与基准测试。按 Akida 1（AKD1500）与 Akida 2（AKD2500）平台组织 model_zoo，示例包括图像分类、ImageNet/AkidaNet、Visual Wake Words、关键词检测、ECG 心律失常分类，每个示例含模型定义、数据加载、训练/评估/基准脚本与 notebook，预训练权重经 Git LFS 存放。可在仿真环境运行，复现延迟与功耗数据需物理开发板或 Akida Cloud 远程 FPGA 访问。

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

- 覆盖训练、转换（cnn2snn）、评估、部署与基准测试的端到端流程
- model_zoo 示例统一布局：脚本与 notebook 两种运行方式，含 Colab 徽章
- 预训练权重以 Git LFS 托管，提供 .h5/_qat.h5/_qat.fbz 三种格式
- 支持 pip extras：[cuda] 用于 GPU 训练，[torch] 提供 onnx2akida 的 PyTorch 路线

## 适用场景

- 为 Akida 芯片训练、量化并转换模型后在开发板上运行
- 在无硬件时用仿真或 Akida Cloud 评估模型精度
- 复现关键词检测、图像分类等示例的延迟与功耗基准

## 场景标签

`模型评测` `教程课程` `模型量化` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L24: Resources for developing and deploying AI models on BrainChip Akida neuromorphic processors — training, conversion,
> L26: > This repository complements the official BrainChip documentation. It focuses on practical, runnable examples and 
> L121: - **Optional extras.** `pip install -e ".[cuda]"` adds the CUDA libraries TensorFlow needs to train on a GPU; eval

## 星数曲线

```mermaid
xychart-beta
    title "Brainchip-Inc/brainchip_devhub 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-28", "2027-01-01"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-13 11 → 2027-01-01 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `07b0edb4a4e2` · [字段定义](../../DATASET.md)*
