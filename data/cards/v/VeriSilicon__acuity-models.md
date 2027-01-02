# VeriSilicon/acuity-models

⭐ 165 · JavaScript · 推送 2026-12-11 · [GitHub](https://github.com/VeriSilicon/acuity-models) · [官网](https://verisilicon.github.io/acuity-models/) · 组织维护

**面向 Vivante NPU 部署的 Acuity 神经网络模型库**

Acuity model zoo 收录由 Acuity 工具链创建或从 Caffe/TensorFlow/PyTorch/TFLite/DarkNet/ONNX 转换的神经网络模型，按分类、检测、人脸识别、分割、超分、姿态估计、Transformer、LLM/VLM、OCR、TTS 等任务组织，每个条目链接到原始模型。仓库配套说明 Acuity 框架的导入、训练后量化、图优化、剪枝与 OpenVX 推理代码生成流程，目标部署平台为 Vivante NPU IP 硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务分类组织的模型清单，含分类/检测/分割/超分/姿态估计等
- LLM/VLM 部分收录 DeepSeek、Gemma、Qwen、InternVL、Whisper 等模型条目
- Acuity 框架支持 PTQ 量化（KL 散度、逐通道量化等）与图优化
- 生成可在 OpenVX 平台运行的推理代码

## 适用场景

- 为 Vivante NPU 硬件寻找可部署的预训练模型
- 通过 Acuity 工具链将主流框架模型量化后部署到边缘设备
- 查阅各任务模型在 Hugging Face 上的原始版本链接

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: ## Acuity Model Zoo
> L3: Acuity model zoo contains a set of popular neural-network models created or converted (from Caffe, Tensorflow, PyTor
> L255: Acuity is a python based neural-network framework built on top of Tensorflow, it provides a set of easy to use hig

## 星数曲线

```mermaid
xychart-beta
    title "VeriSilicon/acuity-models 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-31", "2027-01-02"]
    y-axis "stars" 162 --> 166
    line [163, 164, 165, 165]
```

2026-12-03 163 → 2027-01-02 165（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `70ff5bb706bb` · [字段定义](../../DATASET.md)*
