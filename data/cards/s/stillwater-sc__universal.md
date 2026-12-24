# stillwater-sc/universal

⭐ 507 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/stillwater-sc/universal) · [官网](https://stillwater-sc.github.io/universal/) · 组织维护

**为 AI/DSP/HPC 混合精度算法提供自定义数值类型运算的 C++ 库**

header-only C++ 模板库，提供对原生整数和浮点类型的即插即用替代，用于混合精度算法开发与优化。包含 quarter/half/quad 等特殊 IEEE-754 格式、NVIDIA TensorFloat、Google bfloat16、TI fixpnt，以及 posits、valids、对数、区间、自适应精度等数值系统，每种类型带完整回归测试套件。纯 C++ 模板库无额外依赖，通过 CMake 构建，提供 Docker 容器与命令行检查工具，面向 AI、DSP、HPC、HFT 等领域的算法开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- header-only 即插即用替代原生类型的自定义算术类型库
- 提供 bfloat16、TensorFloat、posits、valids 等多种数值系统
- 纯 C++ 模板库无额外依赖，每种类型带回归测试套件
- 提供 Docker 容器环境与命令行数值检查工具

## 适用场景

- 为深度学习算法探索半精度/bfloat16 等替代精度格式
- 嵌入式应用中定制算术类型以优化性能与能耗
- 研究 IEEE-754 之外的数值系统（如 posits）的可复现计算

## 场景标签

 · 领域:数值计算/算术库

## 证据(README 行号)

> L16: The goal of the Universal Numbers Library is to offer alternatives to native integer and floating-point for mixed-p
> L20: The Universal Library is a ready-to-use header-only library that provides a plug-in replacement for native types an
> L111: The Universal Library is a pure C++ template library without any further dependencies,

## 星数曲线

```mermaid
xychart-beta
    title "stillwater-sc/universal 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-24"]
    y-axis "stars" 504 --> 508
    line [505, 506, 505, 506, 507, 507]
```

2026-11-25 505 → 2026-12-24 507（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `014634477802` · [字段定义](../../DATASET.md)*
