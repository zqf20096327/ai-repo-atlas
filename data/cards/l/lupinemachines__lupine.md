# lupinemachines/lupine

⭐ 2,479 · C++ · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/lupinemachines/lupine) · [官网](https://lupine.sh) · 组织维护

**把远程机器上的 GPU 通过 IP 挂载给无 GPU 机器**

GPU-over-IP 桥接工具：GPU 机器运行 server，CPU-only 机器运行 client，CUDA 驱动调用经 HTTP/2 跨网络转发，本地程序自带 CUDA runtime 库。客户端以 libcuda/NVML/NCCL/nvSHMEM/HIP shim 形式提供，支持多服务器 GPU 聚合为单一设备序号、跨服务器内存拷贝、TCP keepalive 与连接重试、zstd 压缩、TLS 代理、Prometheus 指标、设备 printf 转发与可选 checkpoint provider。以 GHCR Docker 镜像与 Python wheel 分发，本地开发仅需 Docker。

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

- CUDA 驱动 API 与 NVML 经网络转发，仅驱动调用跨网络
- 多服务器 GPU 聚合为单一本地序号列表，支持跨服务器拷贝
- TCP keepalive、连接重试与 zstd 压缩保障长连接稳定
- server 端暴露 Prometheus GPU 指标，支持 SIGTERM 优雅排空

## 适用场景

- 让只有 CPU 的机器使用远程 GPU 跑 CUDA 程序
- 把分散在多台机器的 GPU 聚合给单个训练任务
- 在 NAT/云负载均衡环境下保持长时间 GPU 连接不断开
- 集中监控多台 GPU 主机的显存与利用率

## 场景标签

 · 领域:基础设施/网络与计算虚拟化

## 证据(README 行号)

> L3: LUPINE is a GPU over IP bridge allowing GPUs on remote machines to be attached
> L237: This path derives a small PyTorch client image from the published LUPINE client

## 星数曲线

```mermaid
xychart-beta
    title "lupinemachines/lupine 星数(近 18 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 2452 --> 2481
    line [2454, 2456, 2457, 2454, 2460, 2462, 2467, 2470, 2471, 2472, 2471, 2472, 2474, 2475, 2476, 2477, 2478, 2479]
```

2026-10-31 2,454 → 2026-12-03 2,479（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `9e19de000a87` · [字段定义](../../DATASET.md)*
