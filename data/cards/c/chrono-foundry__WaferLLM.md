# chrono-foundry/WaferLLM

⭐ 132 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/chrono-foundry/WaferLLM) · 组织维护

**面向 Cerebras WSE-3 的晶圆级 LLM 推理核函数与参考实现**

提供 Cerebras WSE-3 上的晶圆级核函数与 LLM 推理参考实现，由 Chrono Foundry 维护：MeshGEMM/MeshGEMV/SUMMA 三个已优化的核函数（附 P=256 实测数据），以及迁移至 WSE-3、仍在优化中的 transformer prefill 与 decode 端到端原型。依赖 Cerebras SDK 2.10.0 与 Python 3.8+，可在真实 WSE-3 系统或 SDK 模拟器上运行，每个核函数自带模拟/上机/基准脚本。项目源自 OSDI '25 论文，另提供商业生产版方案的联系方式。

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

- 三个已优化的晶圆级 GEMM/GEMV/SUMMA 核函数，附 P=256 实测性能
- 端到端 transformer prefill 与 decode 原型（WSE-3 优化中）
- 每个核函数提供 run_sim.sh/run_device.sh/benchmark.sh 一套脚本
- 支持 SDK 模拟器运行（建议 32 GB+ 主机内存）

## 适用场景

- 在 Cerebras WSE-3 上运行晶圆级 LLM 推理核函数基准
- 用 SDK 模拟器做小规模正确性验证
- 研究晶圆级并行的 MeshGEMM/MeshGEMV 原语实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: WaferLLM is an open-source suite of wafer-scale kernels and LLM inference reference implementations for Cerebras WSE
> L23: Requirements: Cerebras SDK 2.10.0, Python 3.8+, and a Cerebras WSE-3 system or the SDK simulator (32 GB+ host RAM r

## 星数曲线

```mermaid
xychart-beta
    title "chrono-foundry/WaferLLM 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 130 --> 133
    line [131, 132, 132]
```

2026-12-17 131 → 2026-12-31 132（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4198b6ebd05b` · [字段定义](../../DATASET.md)*
