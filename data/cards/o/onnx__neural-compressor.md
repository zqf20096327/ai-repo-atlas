# onnx/neural-compressor

⭐ 103 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/onnx/neural-compressor) · 组织维护

**ONNX 模型压缩 Python 库：量化推理模型供 ONNX Runtime 使用**

面向 ONNX 模型的开源 Python 压缩库，提供训练后静态与动态量化、INT4/INT8 权重量化（RTN/AWQ/GPTQ）、逐层量化与 SmoothQuant 工作流，输出可运行于 ONNX Runtime 的模型。附带精度感知调优（搜索量化配置）与常见 ONNX 模型示例。要求 Python 3.11–3.14、已有 ONNX 模型及对应的 ONNX Runtime 执行提供者；静态量化需提供与模型输入匹配的校准数据读取器。README 注明已发布 v1.0 包早于当前源码树的变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 训练后静态/动态量化与 SmoothQuant 工作流
- INT4/INT8 权重量化支持 RTN、AWQ、GPTQ
- 逐层量化降低峰值内存占用
- 精度感知调优自动搜索量化配置

## 适用场景

- 把已有 ONNX 模型量化为 INT8/INT4 后部署到 ONNX Runtime
- 用校准数据做训练后静态量化
- 在内存受限设备上通过逐层量化降低峰值内存
- 搜索满足精度要求的量化配置

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: Neural Compressor is an open-source Python library for compressing ONNX models. It provides post-training static and
> L11: - Post-training static and dynamic quantization

## 星数曲线

```mermaid
xychart-beta
    title "onnx/neural-compressor 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 100 --> 106
    line [103, 101, 102, 103, 105, 104, 103, 103]
```

2026-11-20 103 → 2026-12-19 103（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `48770858e908` · [字段定义](../../DATASET.md)*
