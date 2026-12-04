# lupinemachines/lupine

⭐ 2,479 · C++ · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/lupinemachines/lupine) · [官网](https://lupine.sh) · 组织维护

**GPU over IP 桥：让无 GPU 机器挂载远端 GPU**

LUPINE 在 GPU 机器上运行 server、在 CPU-only 机器上运行 client，通过长连接 TCP/HTTP2 传输 CUDA driver API 与 NVML 调用，使远端 GPU 以本地设备形式出现；程序自带 CUDA runtime，仅 driver 调用跨网络。客户端以 libcuda/NVML/NCCL/nvSHMEM shim 形式分发（Python wheel 或 Docker 镜像），支持多服务器多 GPU 聚合、跨服务器内存拷贝、TLS 代理、TCP keepalive、zstd 压缩、Prometheus 指标、设备 printf 转发与可选 checkpoint provider。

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

- CUDA driver API 与 NVML 的网络转发 shim（libcuda.so.1/libnvidia-ml.so.1）
- 多服务器 GPU 聚合为本地 ordinal 列表，支持跨服务器 DtoD/Peer 拷贝
- TCP keepalive、连接重试与 zstd 压缩保障长连接稳定
- 内置 Prometheus 指标端点与设备 printf 转发

## 适用场景

- 让 CPU-only 机器透明使用远端 GPU 跑 CUDA 程序
- PyTorch 训练任务挂载多台 GPU 主机的设备
- 容器化集群中集中管理与监控远端 GPU 资源

## 场景标签

 · 领域:ML 基础设施/远程 GPU

## 证据(README 行号)

> L3: LUPINE is a GPU over IP bridge allowing GPUs on remote machines to be attached
> L60: work through the driver by itself. Programs run their own CUDA runtime and
> L249: This path derives a small PyTorch client image from the published LUPINE client

## 星数曲线

```mermaid
xychart-beta
    title "lupinemachines/lupine 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2452 --> 2481
    line [2456, 2457, 2454, 2460, 2462, 2467, 2470, 2471, 2472, 2471, 2472, 2474, 2475, 2476, 2477, 2478, 2479, 2479]
```

2026-11-01 2,456 → 2026-12-04 2,479（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `ad50358a81f1` · [字段定义](../../DATASET.md)*
