# bung87/tract

⭐ 5 · Nim · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/bung87/tract) · 个人维护

**Nim 开发者的纯 Nim ONNX CPU 推理引擎**

从 Sonos 的 Rust 项目 tract 移植而来的部分移植版：手写 protobuf 读取器加载 ONNX 模型，构建带符号形状的类型化计算图，执行常量折叠、BatchNorm 融合、死代码消除等图优化后在纯 CPU 运行时上执行，无外部 Nim 依赖。支持列出的 ONNX 算子覆盖逐元素、神经网络、形状数组、归约与控制流等类别；提供 tract CLI（info/dump/run/bench）与 Nimble 包安装。BLAS 与 Apple AMX 加速在运行时动态解析，可编译开关禁用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Nim 实现，仅依赖 Nim 标准库，无外部编译依赖
- 支持大量 ONNX 算子（Conv/LSTM/If/Loop/量化等）与符号维度
- 运行时动态解析 BLAS 与 Apple AMX 加速，可编译开关回退纯 Nim 内核
- 自带 CLI：模型 info/dump/run/bench，支持 .npy 与 raw 输入

## 适用场景

- 在 Nim 项目中直接加载并运行 ONNX 模型做 CPU 推理
- 在无外部依赖的环境里部署视觉类 CNN 模型
- 用 CLI 检查、导出和基准测试 ONNX 计算图

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: A tiny, no-nonsense, self-contained neural network inference engine for Nim,
> L12: executes the result on a portable CPU runtime. It has **no external Nim
> L61: `runtimeForName("default")` returns a CPU `Runtime` supporting

## 星数曲线

```mermaid
xychart-beta
    title "bung87/tract 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-25 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9ae53bca7f1a` · [字段定义](../../DATASET.md)*
