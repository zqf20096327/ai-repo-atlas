# emmtrix/emx-onnx-cgen

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/emmtrix/emx-onnx-cgen) · [官网](https://www.emmtrix.com/wiki/emmtrix_ONNX-to-C_Code_Generator) · 组织维护

**把 ONNX 模型编译成可审计静态 C 代码，面向嵌入式与安全关键系统**

emmtrix ONNX-to-C Code Generator 是一个确定性编译器，将 ONNX 模型（从微控制器小网络到十亿参数级小型语言模型）转换为可移植 C 代码。生成代码无 OS 依赖、无动态分配（可配堆加载）、单线程非重入，内存布局编译期已知，逐位稳定以支持可复现构建。覆盖 ONNX opset 26 与多数 ONNX Runtime 算子，内置模型动物园提供 10 个 SLM（270M–1.2B）的一键编译与 ONNX Runtime 对比验证。安装走 PyPI，发布亦附独立二进制。不支持训练；极限性能优化交由同厂 Edge AI Compiler。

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

- 生成静态、无动态内存与运行时依赖的可审计 C 代码
- ONNX opset 26 与 >99% 算子/官方模型覆盖率，列入官方 ONNX Backend Scoreboard
- 10 个 SLM（Qwen、Llama、Gemma 等 270M–1.2B）端到端编译并与 ONNX Runtime 核对
- 编译期已知内存布局与内存报告（heap peak/static/stack）

## 适用场景

- 把模型固化为裸机或 RTOS 固件中的纯 C 推理代码
- 在嵌入式 Linux/边缘设备上运行量化小型语言模型
- 对认证与代码审查有要求的安全关键系统生成可审计推理实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **emmtrix ONNX-to-C Code Generator (emx-onnx-cgen)** compiles ONNX models to portable, deterministic C code: from ti
> L44: - Serve as the correctness-first ONNX front end for the emmtrix Edge AI Compiler, which takes this C code and optim
> L54: - CLI for ONNX-to-C compilation and verification.

## 星数曲线

```mermaid
xychart-beta
    title "emmtrix/emx-onnx-cgen 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-20", "2026-11-22", "2026-12-04", "2026-12-12"]
    y-axis "stars" 41 --> 47
    line [42, 43, 44, 45, 46, 46]
```

2026-11-13 42 → 2026-12-12 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c1c0a42cf44a` · [字段定义](../../DATASET.md)*
