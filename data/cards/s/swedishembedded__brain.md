# swedishembedded/brain

⭐ 67 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/swedishembedded/brain) · [官网](https://swedishembedded.com/products/brain) · 组织维护

**面向本地/边缘部署的 Rust 训练与推理引擎**

用 Rust 从头实现的 AI 引擎，自带 WGSL 计算内核与执行后端，不依赖 PyTorch 或托管推理服务。功能覆盖训练、微调、量化、评估与推理服务，模型范围包括语言、嵌入、视觉与文档、图像生成、语音、视频与世界模型、3D 重建、时序预测与决策模型。对外暴露 CLI、Rust SDK、OpenAI/Anthropic/OpenRouter 兼容 API 及 D-Bus。构建需 Rust 工具链、CMake 与 C 编译器；GPU 为可选，CPU 后端可运行。模型支持状态按能力矩阵区分 production 与 preview。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四条执行路径：CPU（Cranelift JIT）、wgpu、Native Vulkan、CUDA，另有 Intel NPU 与 Rockchip 集成
- 训练栈含从零训练、LoRA/QLoRA/IA³/DoRA、SFT、DPO/IPO/SimPO/ORPO/KTO 与策略蒸馏
- 通过 OpenAI、Anthropic、OpenRouter 兼容 API、D-Bus 或 Rust SDK 接入
- 按 typed capability manifest 声明每个架构可用的 infer/train/adapter 动作

## 适用场景

- 在本地或受约束硬件上部署并服务语言/视觉/语音模型
- 用自己的数据微调模型并做评估与 checkpoint 管理
- 同一模型代码在工作站、加速服务器、浏览器与边缘设备间迁移
- 通过 OpenAI 兼容 API 向自有应用提供模型服务

## 场景标签

`微调` `推理引擎` `模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: **brain is an open-source AI engine built from first principles in Rust.** It trains, fine-tunes, evaluates, optimiz
> L21: |**brain** (this repository)|**Runs the models.** Inference, training, fine-tuning, quantization and serving.|
> L42: brain is designed for engineers who want to **run AI locally, deploy it onto constrained hardware, adapt it to thei

## 星数曲线

```mermaid
xychart-beta
    title "swedishembedded/brain 星数(近 13 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-28", "2026-11-30"]
    y-axis "stars" 43 --> 69
    line [45, 46, 47, 48, 51, 45, 62, 61, 64, 65, 66, 67, 67]
```

2026-10-28 45 → 2026-11-30 67（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0b3e63f67980` · [字段定义](../../DATASET.md)*
