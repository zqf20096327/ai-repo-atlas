# rustnn/rustnn

⭐ 36 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/rustnn/rustnn) · [官网](https://rustnn.github.io/rustnn/) · 组织维护

**W3C WebNN API 的 Rust 实现，供 Rust/C/C++ 开发者执行神经网络图**

rustnn 将 W3C WebNN JavaScript API（MLContext/MLGraphBuilder/MLGraph/MLTensor）移植为 Rust 库，按上下文创建时选择执行后端：ONNX Runtime、TensorRT-RTX、CoreML、LiteRT、华为 CANN 或 burn-cpu。支持 .webnn/.onnx 图的导入导出、.safetensors 权重保存、ONNX/CoreML/TFLite/CANN 模型导出，并内置 WPT 一致性测试。提供 C ABI 与 C++17 RAII 封装（capi feature）及 rustnn-cli 命令行；Python 用户需使用独立的 pywebnn 包。声明为实验性开发版本，API 不保证稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 实现 W3C WebNN API 全部规范操作的构建器
- 6 种可插拔执行后端，由 power-preference 提示或后端 hint 选择
- 图交换：读取 .webnn/.onnx 图，导出 ONNX/CoreML/TFLite/CANN
- 在仓库内运行上游 WebNN WPT 一致性测试并发布逐操作仪表板

## 适用场景

- 在 Rust 应用中按 WebNN 标准构建并执行神经网络图
- 为跨后端（ONNX Runtime/TensorRT/CoreML/LiteRT/CANN）转换与分发模型图
- 在 C/C++ 项目中通过 C ABI 集成 WebNN 运行时

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  A Rust implementation of the W3C WebNN API with pluggable execution backends.
> L19: - **Backends selected at context creation.** ONNX Runtime, NVIDIA TensorRT-RTX, Apple CoreML,

## 星数曲线

```mermaid
xychart-beta
    title "rustnn/rustnn 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-04", "2026-12-08"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-08 34 → 2026-12-08 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4e80c58b484a` · [字段定义](../../DATASET.md)*
