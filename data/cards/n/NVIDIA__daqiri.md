# NVIDIA/daqiri

⭐ 55 · C++ · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/NVIDIA/daqiri) · [官网](https://www.holoscan.org/daqiri/) · 组织维护

**为科学/工业仪器开发者提供以太网传感器数据到 GPU 的高速采集**

DAQIRI（Data Acquisition for Integrated Real-time Instruments）是 NVIDIA Holoscan 平台的数据采集组件，将以太网数据包直接送入 CPU/GPU 内存。机制上在用户态直接访问 NIC 硬件、绕过 Linux 内核网络栈，并支持 GPUDirect 零拷贝路径；提供 C++ 与 Python API、YAML 配置驱动、包重排序与流导向。目标硬件为 NVIDIA ConnectX-6 Dx 及以后 NIC，非该硬件时可退用内置 Linux Sockets 引擎。以 Apache 2.0 许可发布，按季度出正式版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户态内核旁路的原始以太网收发与 GPUDirect 零拷贝传输
- C++ 与 Python 两种 API，支持 raw Ethernet、RoCE/RDMA、UDP/TCP sockets
- YAML 配置驱动，附配置生成与校验工具
- 提供 agent onboarding skill 辅助安装、配置生成与基准测试

## 适用场景

- 为实时仪器搭建高吞吐传感器数据采集管线
- 构建从以太网数据包到 TensorRT 推理的流水线
- 在 Holoscan SDK 应用中消费采集数据 burst
- 对 NIC 到 GPU 的传输路径做基准测试与调优

## 场景标签

 · 领域:数据采集/实时 AI 数据处理基础设施

## 证据(README 行号)

> L7: DAQIRI (Data Acquisition for Integrated Real-time Instruments) connects data acquisition systems to NVIDIA GPUs for 
> L21: - **High-throughput, low-latency I/O** — Kernel-bypass raw Ethernet and GPUDirect transfers into CPU and GPU memory

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/daqiri 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-02"]
    y-axis "stars" 42 --> 56
    line [43, 44, 45, 43, 46, 48, 49, 50, 52, 53, 54, 55, 55]
```

2026-10-29 43 → 2026-12-02 55（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e28b9a1cc9b2` · [字段定义](../../DATASET.md)*
