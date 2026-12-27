# kraiskil/onnx2c

⭐ 433 · C · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/kraiskil/onnx2c) · 个人维护

**把 ONNX 模型编译为 C 代码的工具，面向微控制器推理**

onnx2c 读取 ONNX 模型文件并生成单个 C 文件，嵌入用户已有项目运行推理。面向 TinyML/微控制器场景：生成代码不做动态内存分配、编译期分配缓冲区、除标准 C 数学库外无库依赖、单文件便于管理。当前实现 166 个 ONNX 算子中的 91 个，明确不支持加速器与训练。构建需 ProtocolBuffers 库与 CMake；提供 Tensor Arena 内存优化、float16/bfloat16 类型支持及 MCU 开发板辅助脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 ONNX 模型生成单文件 C 代码，编译期分配缓冲区、无动态内存
- 多种优化通道：unionize/tensor_arena、Cast 节点折叠、im2col、AVR 常量放入指令内存
- 支持 ONNX float16 与 bfloat16 数据类型（映射到 _Float16/__bf16）
- 提供 MCU 开发板运行辅助脚本，用于训练前评估网络是否适配目标

## 适用场景

- 把 PyTorch/TensorFlow 导出的 ONNX 模型部署到微控制器项目
- 训练前在开发板上试跑网络，确认能装进目标设备
- 在无操作系统的嵌入式环境中以纯 C 运行神经网络推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Onnx2c is a ONNX to C compiler. It will read an ONNX file,
> L6: Onnx2c's target is "Tiny ML", meaning running the inference on microcontrollers. To make this
> L76: At the end of the `model.c` there is a function called 'void entry(...)'.

## 星数曲线

```mermaid
xychart-beta
    title "kraiskil/onnx2c 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 426 --> 434
    line [427, 428, 429, 430, 431, 432, 433, 433]
```

2026-11-28 427 → 2026-12-27 433（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `39117a1a0d58` · [字段定义](../../DATASET.md)*
