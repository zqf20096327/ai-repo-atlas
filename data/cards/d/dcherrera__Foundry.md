# dcherrera/Foundry

⭐ 7 · C · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/dcherrera/Foundry) · [官网](https://teamide.dev/research/) · 个人维护

**用纯 C 重写 11 个核心 Python ML 工具，零依赖可嵌入**

以纯 C 实现 11 个核心 Python ML 工具的对应替代模块：张量/autograd、优化器、LoRA、BPE 分词、数据集加载、safetensors 序列化、注意力与 KV cache、int8/int4 量化、评估指标、进度条及单进程梯度累积。CPU 为基线，构建时可选启用 CUDA、Metal 与 Tenstorrent Blackhole GPU 后端。面向需要无 Python 运行时、可嵌入原生应用、单二进制部署的 ML 开发者；另含 Ingot 无损模型权重压缩模块。需 C11 编译器与 make，从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个模块对应 PyTorch/tokenizers/PEFT 等核心 Python 工具，352 项核心测试
- CPU 基线，构建时可选 CUDA/Metal/Tenstorrent Blackhole 后端
- Ingot 无损模型文件压缩（BF16 safetensors、GGUF Q8_0/K-quants），支持流式解码
- C FFI 可从任意语言调用，可编译为单二进制、无 Python 运行时部署

## 适用场景

- 在不依赖 Python 的原生应用中嵌入训练与推理
- 为 Llama 系模型做 LoRA 训练与量化部署
- 在 Apple Silicon 或 Tenstorrent 卡上运行模型推理
- 对 safetensors/GGUF 权重做无损压缩存储

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Pure C implementations of 11 core Python ML tools. CPU is the baseline; GPU backends exist for CUDA, Metal and Tenst
> L33: |tensor/|PyTorch|Tensor operations + autograd|
> L64: **Prerequisites:** a C11 compiler and `make`. BLAS is optional (`USE_BLAS=1`: Accelerate on

## 星数曲线

```mermaid
xychart-beta
    title "dcherrera/Foundry 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-02 4 → 2026-12-21 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ae781a7eec37` · [字段定义](../../DATASET.md)*
