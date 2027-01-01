# lupinemachines/lupine

⭐ 2,489 · C++ · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/lupinemachines/lupine) · [官网](https://lupine.sh) · 组织维护

**GPU-over-IP 桥：让无 GPU 机器挂载远程 GPU**

LUPINE（前身 SCUDA）通过远程桥接将 GPU 机器上的 GPU 暴露给仅有 CPU 的机器。客户端实现 CUDA driver API（libcuda.so.1/nvcuda.dll）与 NVML 垫片，程序自带 CUDA runtime，仅 driver 调用经网络传输；支持多服务器多 GPU、跨服务器内存拷贝、TLS 代理、TCP keepalive 与 zstd 压缩保持长连接、SIGTERM 优雅排空与可选 checkpoint provider、Prometheus 指标与设备 printf 转发。以 GHCR 镜像与 Python wheel 分发，本地开发需先跑 codegen 再 cmake 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端以 CUDA driver API 与 NVML 垫片形式工作，仅 driver 调用过网络
- 多服务器 GPU 以单一本地序号列表暴露，支持跨服务器 DtoD/Peer 拷贝
- TCP keepalive、连接重试与 zstd 压缩维持长时间空闲连接
- RPC 端口暴露 Prometheus GPU 内存与利用率指标

## 适用场景

- 让没有 GPU 的机器运行 CUDA 程序，访问远端 GPU
- 将多台 GPU 服务器的设备聚合给单个客户端进程
- 用 PyTorch 在 CPU-only 机器上跑远程 GPU 训练测试

## 场景标签

 · 领域:基础设施/GPU 计算

## 证据(README 行号)

> L3: LUPINE (formerly SCUDA) is a GPU over IP bridge allowing GPUs on remote machines
> L58: The client is the CUDA driver API (`libcuda.so.1` / `libcuda.dylib` /
> L61: libraries against it, so only driver calls cross the wire. The Python

## 星数曲线

```mermaid
xychart-beta
    title "lupinemachines/lupine 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2477 --> 2491
    line [2478, 2479, 2481, 2482, 2483, 2484, 2483, 2484, 2486, 2487, 2490, 2489, 2489]
```

2026-12-02 2,478 → 2027-01-01 2,489（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3442a4a354f3` · [字段定义](../../DATASET.md)*
