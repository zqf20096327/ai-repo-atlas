# lupinemachines/lupine

⭐ 2,486 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/lupinemachines/lupine) · [官网](https://lupine.sh) · 组织维护

**GPU over IP 网桥：让无 GPU 机器远程挂载远端 GPU**

LUPINE 通过 libcuda.so.1/NVML 等 shim 拦截 CUDA 驱动调用并经 HTTP/2/TCP 转发到远端 GPU 服务器，使 CPU-only 机器上的程序（如 PyTorch 训练、nvidia-smi）直接使用远程 GPU；程序自带 CUDA runtime，仅驱动调用跨网络。支持多服务器多 GPU 聚合为本地序号列表、跨服务器 DtoD/peer 拷贝、TLS 代理、Prometheus 指标、SIGTERM 优雅排水与可选 checkpoint provider、TCP keepalive 与连接重试。提供 GHCR server/client 镜像与 Python wheel；服务器镜像可经 ROCm HIP 服务 AMD GPU。跨服务器直传与 cuMemcpy3DPeer 尚未实现。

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

- shim 拦截 CUDA 驱动调用，仅驱动调用跨网络传输
- 多服务器 GPU 聚合为单一本地序号列表，支持跨服务器 DtoD/peer 拷贝
- 内置 TCP keepalive、连接重试、zstd 压缩与 Prometheus /metrics 端点
- server 镜像经 ROCm HIP 同时支持 NVIDIA 与 AMD GPU

## 适用场景

- 让 CPU-only 服务器或笔记本远程使用机房/云上 GPU 跑 CUDA 程序
- 将多台 GPU 机器的设备聚合给单进程训练任务使用
- 在 NAT/防火墙等中间盒环境下保持长连接训练稳定
- 通过 /metrics 监控远程 GPU 的内存与利用率

## 场景标签

 · 领域:GPU/网络基础设施

## 证据(README 行号)

> L3: LUPINE is a GPU over IP bridge allowing GPUs on remote machines to be attached
> L60: work through the driver by itself. Programs run their own CUDA runtime and
> L248: This path derives a small PyTorch client image from the published LUPINE client

## 星数曲线

```mermaid
xychart-beta
    title "lupinemachines/lupine 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2471 --> 2487
    line [2472, 2474, 2475, 2476, 2477, 2478, 2479, 2481, 2482, 2483, 2484, 2483, 2484, 2486]
```

2026-11-24 2,472 → 2026-12-23 2,486（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `944249a14448` · [字段定义](../../DATASET.md)*
