# OpenAgentsInc/psionic

⭐ 21 · Jai · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/OpenAgentsInc/psionic) · 组织维护

**纯 Coax 编写的 ML 推理与训练引擎（Metal 4/CUDA/CPU）**

Psionic 是用 Coax 语言实现的 ML 推理与训练引擎，支持 Metal 4、CUDA、Cloud TPU PJRT 与 CPU 后端，包含张量/自动微分/训练/后训练/推理/服务库与 GPU kernels、平台 shim 及构建脚本。提供 Pylon compute-mesh 网格协议、本地 OpenAI 兼容 serving 命令（psionic-qwen4-serve 等），附《The Psionic Book》文档与 protobuf schema。历史信息显示其由早期 Rust 实现迁移而来，仓库提供预编译 sidecar 二进制与源码子模块两种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Metal 4 / CUDA / Cloud TPU PJRT / CPU 多后端
- 提供 OpenAI 兼容的本地 serving 命令
- 内置 Pylon compute-mesh 协议与 protobuf schema
- 提供预编译 sidecar 二进制与 SHA256 校验

## 适用场景

- 本地运行 OpenAI 兼容的模型推理服务
- 在 Metal/CUDA/CPU 后端做训练与后训练
- 以子模块方式将引擎集成到 Coax 项目

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: **Psionic** — pure-Coax ML inference & training engine (Metal 4 / CUDA / Cloud TPU PJRT / CPU), Pylon compute-mesh p
> L18: - `psionic/` — Core tensor/autodiff/training/post-training/inference/serving/mesh/robotics Coax libraries (`lib/`),

## 星数曲线

```mermaid
xychart-beta
    title "OpenAgentsInc/psionic 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-22", "2026-12-24"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-04 19 → 2026-12-24 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d3bb0cae03ab` · [字段定义](../../DATASET.md)*
