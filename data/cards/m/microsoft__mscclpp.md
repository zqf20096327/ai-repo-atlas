# microsoft/mscclpp

⭐ 589 · C++ · MIT · 推送 2026-12-21 · [GitHub](https://github.com/microsoft/mscclpp) · [官网](https://microsoft.github.io/mscclpp/) · 组织维护

**给分布式 GPU 应用开发者提供的 GPU 驱动通信栈**

MSCCL++ 是面向 AI 推理与分布式 GPU 应用的 GPU 驱动通信栈，暴露跨 CUDA、HIP、C++、Python 的轻量 GPU 间通信抽象，支持在 GPU 内核中直接发起 put/get/accumulate/signal 等单侧零拷贝原语，使通信与计算重叠并按负载定制集合通信。提供统一的 NVLink/xGMI、InfiniBand/RoCE 通道模型，含 NCCL/RCCL 兼容 API shim、Python DSL、MoE 专家并行模块。可通过带平台 extra 的 pip 包安装或从源码构建，CUDA 与 ROCm 单元/集成测试均有 CI 覆盖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端发起的单侧零拷贝通信原语（put/get/accumulate/signal/flush/wait）
- 跨 NVLink/xGMI 与 InfiniBand/RoCE 的统一通道模型（MemoryChannel/PortChannel/SwitchChannel）
- 提供 NCCL/RCCL 兼容 API shim、Python DSL 与 mscclpp.ep 专家并行模块
- 支持 CUDA 与 ROCm 平台，含单元与集成测试流水线

## 适用场景

- 为 AI 推理服务定制 GPU 间集合通信
- 运行 MoE 模型的专家并行 dispatch/combine
- 在 CUDA/HIP 内核中直接编程跨节点 RDMA 通道
- 以 drop-in shim 替换现有 NCCL/RCCL 调用

## 场景标签

 · 领域:AI 基础设施/分布式计算

## 证据(README 行号)

> L17: A GPU-driven communication stack for scalable AI inference and distributed GPU applications.
> L27: MSCCL++ exposes lightweight, GPU-driven inter-GPU communication abstractions across CUDA, HIP, C++, and Python. Ins
> L33: - **Multiple entry points:** Use the drop-in NCCL/RCCL API shim, author custom collectives in Python with the MSCCL

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/mscclpp 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-29", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 575 --> 590
    line [576, 577, 578, 579, 581, 582, 584, 586, 587, 589, 589]
```

2026-11-23 576 → 2026-12-22 589（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1588b61641d2` · [字段定义](../../DATASET.md)*
