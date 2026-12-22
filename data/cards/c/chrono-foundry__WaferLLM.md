# chrono-foundry/WaferLLM

⭐ 131 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/chrono-foundry/WaferLLM) · 组织维护

**面向 Cerebras WSE-3 的晶圆级 LLM 推理内核与参考实现**

提供针对 Cerebras WSE-3（Cerebras SDK 2.10.0）的晶圆级算子与 LLM 推理参考实现，包含 MeshGEMM/MeshGEMV/SUMMA 三个已优化的矩阵运算内核（各自提供模拟器正确性验证、真机运行与基准测试脚本），以及处于优化中的端到端 transformer Prefill/Decode 原型。配套 OSDI '25 论文，并在模拟器与真机两条路径上均可运行。维护方同时提供商业化的生产级晶圆推理系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 WSE-3 优化参考内核（MeshGEMM/MeshGEMV/SUMMA），各附 P=256 实测数据
- 端到端 transformer Prefill/Decode 原型（WSE-3 优化进行中）
- 每个内核自带 run_sim.sh/run_device.sh/benchmark.sh 运行脚本
- 支持 SDK 模拟器运行（建议 32GB+ 主机内存）

## 适用场景

- 在 Cerebras WSE-3 系统上运行晶圆级 LLM 推理参考实现
- 通过 SDK 模拟器在没有真机的环境下验证内核正确性
- 研究晶圆级并行与片上 mesh 通信原语（引用 OSDI '25 论文）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: WaferLLM is an open-source suite of wafer-scale kernels and LLM inference reference implementations for Cerebras WSE
> L23: Requirements: Cerebras SDK 2.10.0, Python 3.8+, and a Cerebras WSE-3 system or the SDK simulator (32 GB+ host RAM r

## 星数曲线

```mermaid
xychart-beta
    title "chrono-foundry/WaferLLM 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 130 --> 132
    line [131, 131]
```

2026-12-17 131 → 2026-12-22 131（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `97658834cd3a` · [字段定义](../../DATASET.md)*
