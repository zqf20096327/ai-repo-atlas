# onnxsim/onnxsim

⭐ 4,423 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/onnxsim/onnxsim) · [官网](https://onnxsim.github.io/onnxsim/) · 个人维护

**面向部署者的 ONNX 模型简化工具：常量折叠与图优化**

ONNX Simplifier 读取 ONNX 模型，通过形状推断、图优化与常量折叠的不动点迭代消除冗余算子，输出简化后的等价模型。提供命令行、Python API、零安装网页版、npm 包、C API 与 Rust 封装等多种运行方式。支持固定/动态输入形状、子图简化、自定义算子保留、opset 转换，并可选导出 TFLite/Core ML/MLIR/GGUF/Safetensors 格式；z3 求解器可用时可默认运行等价性证明。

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

- 形状推断 + 图优化 + 常量折叠的固定点简化流程
- 可选在 N 个随机输入上校验简化前后模型一致性
- 支持 If/Loop/Scan 子图与 TensorRT 插件等自定义算子
- CLI、Python、Web、npm、C API、Rust 多形态分发

## 适用场景

- 导出 PyTorch 模型后清理冗余算子再部署
- 把动态 shape 模型固定为静态 shape
- 将 ONNX 模型转换为 TFLite/Core ML 用于端侧部署

## 场景标签

 · 领域:深度学习模型部署工具链

## 证据(README 行号)

> L31: ONNX Simplifier is presented to simplify the ONNX model. It infers the whole computation graph
> L139: - **Many ways to run it.** A zero-install web version, a Python
> L141:  C++ core. onnxruntime is optional; onnxsim falls back to the onnx reference

## 星数曲线

```mermaid
xychart-beta
    title "onnxsim/onnxsim 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4420 --> 4425
    line [4423, 4422, 4421, 4422, 4421, 4422, 4423, 4422, 4423, 4424, 4423, 4423]
```

2026-11-28 4,423 → 2026-12-27 4,423（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b2a4a494225a` · [字段定义](../../DATASET.md)*
