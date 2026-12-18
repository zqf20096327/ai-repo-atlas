# swedishembedded/brain

⭐ 76 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/swedishembedded/brain) · [官网](https://swedishembedded.com/products/brain) · 组织维护

**Rust 编写的本地 AI 训练与推理引擎：训练、微调、量化并部署模型**

用 Rust 从头构建的 AI 引擎，包含自有 WGSL 计算内核与执行后端，不依赖 PyTorch；提供推理、训练、微调、量化与服务功能，覆盖文本、嵌入、视觉、语音、图像生成、视频、预测、决策、3D 重建等模型类别。通过 CLI、Rust SDK、OpenAI 兼容 HTTP API、D-Bus 与 stdio 接口接入。面向想在本地运行、部署到受限硬件、用自有数据适配模型或阅读修改引擎本身的工程师；需 Rust 工具链、CMake 与 C 编译器编译，GPU 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种执行路径：CPU（Cranelift JIT）、wgpu、原生 Vulkan、CUDA
- 训练栈：从头训练、全参微调、LoRA/QLoRA、SFT、DPO/IPO/SimPO/ORPO 等
- 自带 GGUF 与 safetensors 工作流、KV-cache 管理与量化执行
- 以能力清单（capability manifest）声明各架构可用动作

## 适用场景

- 在自有硬件上本地运行语言/视觉/语音模型并提供 OpenAI 兼容 API
- 在受限设备或边缘硬件上部署模型
- 用自己的数据微调、做偏好学习或从零训练模型
- 阅读并修改引擎内核与训练循环本身

## 场景标签

`推理引擎` `微调` `模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: **brain is an open-source AI engine built from first principles in Rust.** It trains, fine-tunes, evaluates, optimiz
> L21: |**brain** (this repository)|**Runs the models.** Inference, training, fine-tuning, quantization and serving.|
> L35: |**Independence from a framework runtime**|A Rust-native engine with its own WGSL compute kernels, native CUDA fast

## 星数曲线

```mermaid
xychart-beta
    title "swedishembedded/brain 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 63 --> 77
    line [64, 65, 66, 67, 68, 69, 70, 74, 75, 76, 76]
```

2026-11-19 64 → 2026-12-18 76（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ca6f080774c1` · [字段定义](../../DATASET.md)*
