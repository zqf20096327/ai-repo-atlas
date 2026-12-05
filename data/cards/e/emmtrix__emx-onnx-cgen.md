# emmtrix/emx-onnx-cgen

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/emmtrix/emx-onnx-cgen) · [官网](https://www.emmtrix.com/wiki/emmtrix_ONNX-to-C_Code_Generator) · 组织维护

**面向嵌入式与安全关键系统的 ONNX 转 C 编译器**

将 ONNX 模型编译为可移植、确定性的 C 代码，生成的代码不依赖操作系统服务或外部运行时，可通过静态存储类选项实现完全免动态分配，适用于裸机、RTOS 及需认证的资源受限目标。提供 CLI（compile/verify 两个子命令）、ONNX backend 接口两种使用方式，可与 ONNX Runtime 做端到端数值验证；作为 emmtrix Edge AI Compiler 的正确性优先前端，后者再做目标优化。模型需静态形状导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编译生成无 OS 依赖、仅用标准 C 头文件的静态 C 代码
- 支持 ONNX opset 26 标准算子集，覆盖率 >99%，列入官方 ONNX Backend Scoreboard
- 位稳定代码生成，输出适合认证与代码审查
- GitHub release 附独立二进制包与 CycloneDX 1.6 SBOM

## 适用场景

- 把深度学习模型部署到微控制器裸机固件
- 为需要认证的安全关键系统生成可审计的推理代码
- 在 flash 受限的嵌入式场景将大权重外置为 .bin 文件加载

## 场景标签

 · 领域:AI 编译器/边缘部署

## 证据(README 行号)

> L7: **emmtrix ONNX-to-C Code Generator (emx-onnx-cgen)** compiles ONNX models to portable, deterministic C code for deep
> L40: - Serve as the correctness-first ONNX front end for the emmtrix Edge AI Compiler, which takes this C code and optim
> L50: - CLI for ONNX-to-C compilation and verification.

## 星数曲线

```mermaid
xychart-beta
    title "emmtrix/emx-onnx-cgen 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-16", "2026-11-20", "2026-11-22", "2026-12-04", "2026-12-05"]
    y-axis "stars" 39 --> 47
    line [40, 42, 43, 44, 45, 46, 46]
```

2026-11-02 40 → 2026-12-05 46（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d638a9dfecd0` · [字段定义](../../DATASET.md)*
