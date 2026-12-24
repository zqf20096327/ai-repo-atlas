# onnxsim/onnxsim

⭐ 4,424 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/onnxsim/onnxsim) · [官网](https://onnxsim.github.io/onnxsim/) · 个人维护

**简化 ONNX 模型的工具：常量折叠与图优化**

ONNX Simplifier 对 ONNX 模型执行形状推断、图优化和常量折叠的定点迭代，用常量输出替换冗余算子，输出更简单的模型。提供 Web 版（浏览器本地运行）、Python 包与 onnxsim CLI、C API、Rust 封装和 npm 包，共用同一 C++ 核心。支持固定/动态输入形状、自定义算子保留、opset 转换、子图简化，并可导出为 safetensors/GGUF/Core ML/TFLite/MLIR 等格式；onnx 是唯一必需依赖，其余组件均为可选安装。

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

- 常量折叠、形状推断与图优化（onnx-optimizer pass）的定点迭代
- 正确性检查：随机输入对比原模型，z3 求解器等价性证明
- 多种绑定与导出：Python/CLI/C/Rust/npm，及 Core ML/TFLite/MLIR/GGUF
- 保留 TensorRT 插件等自定义算子并自动拾取已注册 schema

## 适用场景

- 导出 PyTorch/Detectron2 模型到 ONNX 后做部署前简化
- 把动态形状模型固定为静态形状以便推理部署
- 将简化后的模型转换为 Core ML 或 TFLite 格式
- 量化后用 QAT 微调恢复精度

## 场景标签

 · 领域:深度学习/模型部署工具链

## 证据(README 行号)

> L31: ONNX Simplifier is presented to simplify the ONNX model. It infers the whole computation graph
> L136: - **Many ways to run it.** A zero-install web version, a Python

## 星数曲线

```mermaid
xychart-beta
    title "onnxsim/onnxsim 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 4420 --> 4425
    line [4421, 4422, 4423, 4422, 4421, 4422, 4421, 4422, 4423, 4422, 4423, 4424, 4424]
```

2026-11-25 4,421 → 2026-12-24 4,424（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `344c75086767` · [字段定义](../../DATASET.md)*
