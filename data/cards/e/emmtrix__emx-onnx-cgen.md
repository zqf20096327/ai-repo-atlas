# emmtrix/emx-onnx-cgen

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/emmtrix/emx-onnx-cgen) · [官网](https://www.emmtrix.com/wiki/emmtrix_ONNX-to-C_Code_Generator) · 组织维护

**给嵌入式/安全关键系统的确定性 ONNX 转 C 编译器**

emmtrix ONNX-to-C Code Generator 将 ONNX 模型编译为可移植、确定性、可审计的 C 代码，目标从微控制器上的小型网络到十亿参数级小语言模型（SLM）。生成代码无 OS 依赖、无运行时、默认无动态分配，静态内存布局在编译期确定，支持 KV cache 持久状态缓冲与 8-bit 量化算子；覆盖 ONNX opset 26，并与 ONNX Runtime 做端到端验证比对。面向安全关键固件、资源受限嵌入式与边缘设备上的本地语言模型场景。经 PyPI 或 GitHub 独立二进制包安装，Python ≥3.10。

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

- 生成静态、可审计 C 代码：无动态内存、无 OS/运行时依赖、确定性控制流
- 覆盖 ONNX opset 26，官方 backend 覆盖率报告 >99%，列入 ONNX Backend Scoreboard
- 十个 270M–1.2B 参数 SLM（Qwen、Llama、Gemma、ERNIE 4.5 等）可端到端编译
- 支持安全关键固件、外部权重加载与边缘 SLM 三类使用场景

## 适用场景

- 把神经网络或小型语言模型编译为裸机/RTOS 固件中的 C 代码
- 在需要认证与代码审查的安全关键系统中部署模型推理
- 在边缘设备上以自包含 C 实现运行本地语言模型助手
- 以 ONNX Runtime 为基准验证生成代码的正确性

## 场景标签

 · 领域:嵌入式 AI/编译器工具链

## 证据(README 行号)

> L7: **emmtrix ONNX-to-C Code Generator (emx-onnx-cgen)** compiles ONNX models to portable, deterministic C code: from ti
> L44: - Serve as the correctness-first ONNX front end for the emmtrix Edge AI Compiler, which takes this C code and optim
> L164: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "emmtrix/emx-onnx-cgen 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 48]
```

2026-11-26 45 → 2026-12-25 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4d9e825a6648` · [字段定义](../../DATASET.md)*
