# aws-neuron/torch-neuronx

⭐ 141 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/aws-neuron/torch-neuronx) · [官网](https://awsdocs-neuron.readthedocs-hosted.com/en/latest/torch/index.html) · 组织维护

**给开发者在 AWS Trainium 芯片上运行/训练 PyTorch 模型的后端**

torch-neuronx 是 AWS Trainium 的原生 PyTorch 后端，通过 PrivateUse1 机制向上游 PyTorch 添加 `neuron` 设备，用户沿用现有 PyTorch API 将模型移至该设备进行训练或推理。默认 eager 执行，可选 torch.compile 编译加速，支持 torch.distributed、DTensor 与功能集合通信做分布式训练，可通过 nki.jit 定义 NKI 自定义算子并注册为 PyTorch 操作符。README 列明静态形状、仅连续张量、float64 以 float32 运行等限制；需要 Trn2/Trn3 实例、Python 3.12+ 与 Neuron 驱动/运行时。Beta 阶段，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 PrivateUse1 添加 neuron 设备，沿用既有 PyTorch API 做 eager 训练与推理
- torch.compile 的 neuron 后端支持全图编译，可选模式仅 default
- 支持 torch.distributed、DTensor、功能集合通信的多节点分布式训练
- NKI 自定义算子可在 eager 模式与编译图内调用，并支持注册反向传播

## 适用场景

- 在 Trainium 实例上以最小改动迁移现有 PyTorch 模型
- 为 Llama/Qwen/Whisper 等模型做 Trainium 上的编译加速与生成
- 多节点 FSDP/张量并行训练
- 在 PyTorch 工作流中调用 NKI 自定义内核

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: torch-neuronx is the native PyTorch backend for AWS Trainium. It adds a `neuron` device to upstream PyTorch through 
> L7: - **Distributed training.** `torch.distributed`, DTensor, and functional collectives run on Neuron devices, for data
> L12: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "aws-neuron/torch-neuronx 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 119 --> 143
    line [132, 121, 135, 136, 137, 138, 140, 139, 141, 140, 141, 141]
```

2026-11-02 132 → 2026-12-05 141（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `92514254d51d` · [字段定义](../../DATASET.md)*
