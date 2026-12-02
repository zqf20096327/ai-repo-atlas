# microsoft/mscclpp

⭐ 578 · C++ · MIT · 推送 2026-12-01 · [GitHub](https://github.com/microsoft/mscclpp) · [官网](https://microsoft.github.io/mscclpp/) · 组织维护

**面向分布式 GPU 应用的 GPU 驱动通信栈，供 AI 系统集成**

微软开源的 GPU 间通信栈，提供 CUDA、C 和 Python 三层抽象：低层允许在 GPU kernel 内直接实现 AllReduce 等集合通信逻辑，高层通过 Python 接口构建并传入 kernel。核心机制包括单边零拷贝的 put/get/signal/flush/wait 原语、统一覆盖 NVLink/xGMI 与 InfiniBand 的接口抽象，以及 PortChannel/MemoryChannel 两类通道和可自定义的主机端代理。面向需要定制通信逻辑的分布式 GPU 应用开发者，README 提供 AllReduce 吞吐与 NCCL 的基准对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供从贴近硬件到贴近应用 API 的多层轻量通信抽象
- 单边零拷贝同步/异步原语 put()/get()/signal()/flush()/wait()
- 统一抽象覆盖本地/远程 GPU 及 NVLink/xGMI/InfiniBand 链路
- 提供 Python 绑定，并支持用户自定义主机端 proxy

## 适用场景

- 为 LLM 推理的张量并行实现定制集合通信
- 在 GPU kernel 内实现通信与计算重叠的逻辑
- 构建需要跨节点 GPU 通信的分布式训练或推理系统

## 场景标签

 · 领域:AI 基础设施/GPU 通信

## 证据(README 行号)

> L17: A GPU-driven communication stack for scalable AI applications.
> L27: MSCCL++ redefines inter-GPU communication interfaces, thereby delivering a highly efficient and customizable commun
> L45: The key motivation behind these results is scaling of inference for LLM models using tensor parallelism. LLM reques

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/mscclpp 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 564 --> 579
    line [568, 569, 565, 570, 572, 575, 576, 577, 578, 578]
```

2026-10-29 568 → 2026-12-02 578（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `9e580623b367` · [字段定义](../../DATASET.md)*
