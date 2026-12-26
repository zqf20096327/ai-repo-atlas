# born-ml/born

⭐ 147 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/born-ml/born) · [官网](https://pkg.go.dev/github.com/born-ml/born) · 组织维护

**面向 Go 开发者的纯 Go 深度学习框架，模型编译为单一二进制部署**

Born 是受 Burn（Rust）启发的 Go 深度学习框架，提供张量运算、自动微分、神经网络模块、优化器与损失函数。支持 CPU 与纯 Go 实现的 WebGPU 后端（38+ GPU 算子），无需 CGO；提供 ONNX/GGUF/SafeTensors 模型导入与 `.born` 原生格式导出，LLM 推理部分包含 Flash Attention 2、KV-Cache、投机解码与流式文本生成。要求 Go 1.27+，从源码构建，官方验证模型为 TinyLlama 1.1B；WebGPU 后端当前仅在 Windows (D3D12) 支持，Vulkan/Metal/CUDA 后端处于计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Go 实现、零 CGO，交叉编译与单二进制部署
- WebGPU GPU 加速后端，38+ GPU 算子
- ONNX/GGUF/SafeTensors 模型导入，支持 LLaMA 类模型推理
- 泛型类型安全 API 与自动微分

## 适用场景

- 在 Go 后端中训练与部署 ML 模型，不引入 Python 运行时
- 加载 PyTorch/TensorFlow 导出的 ONNX 或 GGUF 模型做推理
- 在浏览器中通过 WebAssembly 运行推理

## 场景标签

 · 领域:机器学习框架

## 证据(README 行号)

> L19: Born is a modern deep learning framework for Go, inspired by Burn (Rust). Build ML models in pure Go and deploy as 
> L53: - **Autodiff** - Automatic differentiation via decorator pattern

## 星数曲线

```mermaid
xychart-beta
    title "born-ml/born 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-14", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 142 --> 148
    line [143, 144, 145, 144, 145, 146, 147, 147]
```

2026-11-27 143 → 2026-12-26 147（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2e776bd49eed` · [字段定义](../../DATASET.md)*
