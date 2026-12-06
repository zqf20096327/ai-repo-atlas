# emmtrix/emx-onnx-cgen

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/emmtrix/emx-onnx-cgen) · [官网](https://www.emmtrix.com/wiki/emmtrix_ONNX-to-C_Code_Generator) · 组织维护

**把 ONNX 模型编译为嵌入式可审计 C 代码的确定性编译器**

面向嵌入式与安全关键系统的 ONNX 转 C 编译器：将模型编译为静态、可审计的 C 代码，默认无动态内存分配、无操作系统依赖与外部运行时，支持标准 ONNX opset 26。覆盖从微控制器小型网络到十亿参数级小型语言模型（含 KV cache 持久状态缓冲）的场景，输出内存报告并可与 ONNX Runtime 做端到端验证比对。PyPI 安装，GitHub 发布另附免 Python 的独立二进制；面向深度嵌入式、RTOS 及边缘设备开发者。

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

- 静态、编译期已知内存布局，默认无需分配器
- 确定性控制流与位级可复现的代码生成，生成可审计 C 代码
- 支持 opset 26，官方 ONNX 后端模型覆盖 >99%
- 模型动物园提供 270M–1.2B 十个 SLM 的一键编译

## 适用场景

- 把 ONNX 模型部署到无 OS 的裸机固件或 RTOS 设备
- 在边缘设备上以自包含 C 代码运行小型语言模型
- 需要可审计生成代码的安全关键认证项目
- 用 ONNX Runtime 验证编译输出的正确性

## 场景标签

 · 领域:嵌入式/编译工具链

## 证据(README 行号)

> L7: **emmtrix ONNX-to-C Code Generator (emx-onnx-cgen)** compiles ONNX models to portable, deterministic C code: from ti
> L41: - Clean, pass-based compiler architecture (import → normalize → optimize → lower → emit).
> L54: - CLI for ONNX-to-C compilation and verification.

## 星数曲线

```mermaid
xychart-beta
    title "emmtrix/emx-onnx-cgen 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-16", "2026-11-20", "2026-11-22", "2026-12-04", "2026-12-06"]
    y-axis "stars" 39 --> 47
    line [40, 42, 43, 44, 45, 46, 46]
```

2026-11-06 40 → 2026-12-06 46（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d903aa1a4b54` · [字段定义](../../DATASET.md)*
