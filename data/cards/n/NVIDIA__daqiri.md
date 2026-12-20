# NVIDIA/daqiri

⭐ 58 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/daqiri) · [官网](https://www.holoscan.org/daqiri/) · 组织维护

**面向开发者的实时传感器数据采集库，直连 NVIDIA GPU 处理**

DAQIRI（Data Acquisition for Integrated Real-time Instruments）提供用户态直接访问网卡、绕过 Linux 内核网络栈的数据采集能力，支持通过 GPUDirect 零拷贝把以太网帧写入 CPU/GPU 内存，是 NVIDIA Holoscan 平台的组成部分。提供 C++ 与 Python API、YAML 配置驱动、硬件流导向与包重排序；目标网卡为 ConnectX-6 Dx 及以上，峰值性能需 SmartNIC 与支持 GPUDirect 的 GPU，任何网卡可经内置 Linux Sockets 引擎使用。按季度发布正式版本，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核旁路的原始以太网 I/O 与 GPUDirect 零拷贝传输
- C++ 与 Python 双 API，YAML 配置驱动并含配置生成/校验工具
- 支持 RoCE/RDMA、Linux UDP/TCP sockets 与实验性 PCIe stream
- 提供 agent 技能辅助上手、配置生成与首个基准运行

## 适用场景

- 科学/工业仪器的实时流数据采集与 GPU 端处理
- 搭建从网络包到 TensorRT 推理的流水线
- 高性能网卡上的低延迟数据收发与基准调优

## 场景标签

 · 领域:数据采集/实时系统基础设施

## 证据(README 行号)

> L5: **Send and receive data in CPU and GPU memory over Ethernet or experimental PCIe streams.**
> L7: DAQIRI (Data Acquisition for Integrated Real-time Instruments) connects data acquisition systems to NVIDIA GPUs for 
> L29: - **Common C++ and Python APIs** — Build applications using raw Ethernet, RoCE/RDMA, Linux UDP/TCP sockets, or prog

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/daqiri 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 51 --> 59
    line [52, 53, 54, 55, 56, 57, 58, 58]
```

2026-11-21 52 → 2026-12-20 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5b9ff0fc29dc` · [字段定义](../../DATASET.md)*
