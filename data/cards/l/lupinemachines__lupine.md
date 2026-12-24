# lupinemachines/lupine

⭐ 2,487 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/lupinemachines/lupine) · [官网](https://lupine.sh) · 组织维护

**让无 GPU 机器远程挂载远端 GPU 的 IP 桥接工具**

LUPINE 以服务端/客户端形式把远程主机上的 GPU 通过网络暴露给 CPU-only 机器：客户端实现 CUDA driver API、NVML 及 Linux 上的 NCCL/nvSHMEM shim，程序自带 CUDA runtime，仅驱动调用走网络。通过官方 GHCR 镜像以 Docker 运行，支持多服务器多 GPU 聚合为统一设备序号、跨服务器设备间拷贝（经客户端中转）、TLS 代理、TCP keepalive 与连接重试、zstd 压缩、Prometheus 指标、设备 printf 转发及可选 checkpoint provider。服务器镜像可服务 NVIDIA 或 AMD GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端实现 libcuda/NVML/NCCL/nvSHMEM shim，仅驱动调用过网络
- 多服务器 GPU 聚合为单一设备序号列表，支持跨服务器拷贝（客户端中转）
- TCP keepalive、指数退避连接重试与 zstd 压缩保障长连接
- 服务端暴露 Prometheus GPU 指标与 SIGTERM 优雅排水

## 适用场景

- 让 CPU-only 机器使用远端机器上的 GPU 跑 CUDA 程序
- 在 PyTorch 训练中把计算放到另一台 GPU 机器
- 通过单一入口管理多台 GPU 主机的设备访问

## 场景标签

 · 领域:计算基础设施/GPU 虚拟化

## 证据(README 行号)

> L3: LUPINE is a GPU over IP bridge allowing GPUs on remote machines to be attached
> L61: libraries against it, so only driver calls cross the wire. The Python

## 星数曲线

```mermaid
xychart-beta
    title "lupinemachines/lupine 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2471 --> 2487
    line [2472, 2474, 2475, 2476, 2477, 2478, 2479, 2481, 2482, 2483, 2484, 2483, 2484, 2486, 2486]
```

2026-11-25 2,472 → 2026-12-24 2,486（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c51fcf013466` · [字段定义](../../DATASET.md)*
