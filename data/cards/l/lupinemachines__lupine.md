# lupinemachines/lupine

⭐ 2,489 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lupinemachines/lupine) · [官网](https://lupine.sh) · 组织维护

**让无 GPU 机器通过网络挂载远程 GPU 的桥接工具**

LUPINE（前身为 SCUDA）以客户端/服务端形式将远程机器上的 GPU 经 IP 挂载到仅 CPU 的机器：客户端实现 CUDA driver API（libcuda.so.1 等）与 NVML 的 shim，程序自带 CUDA runtime，仅 driver 调用跨网络传输。支持多服务器多 GPU、跨服务器设备间拷贝、TCP keepalive 与连接重试、zstd 压缩、Prometheus 指标、设备 printf 转发、可选 checkpoint provider。通过 GHCR 镜像部署，客户端 Linux 需 glibc 2.28+。README 中的示例为在 CPU 机器上运行 PyTorch 训练测试。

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

- 客户端实现 CUDA driver API 与 NVML shim，仅 driver 调用跨网络
- 支持多服务器 GPU 聚合与跨服务器 device-to-device 拷贝
- TCP keepalive、连接重试与 zstd 压缩保障长连接稳定性
- 服务端在 RPC 端口暴露 Prometheus GPU 指标

## 适用场景

- 让只有 CPU 的机器使用远端机器上的 GPU 运行 CUDA 程序
- 在无 GPU 的开发机上跑 PyTorch 训练脚本连远程 GPU
- 跨多台 GPU 服务器聚合设备供单进程使用

## 场景标签

 · 领域:基础设施/远程 GPU 访问

## 证据(README 行号)

> L3: LUPINE (formerly SCUDA) is a GPU over IP bridge allowing GPUs on remote machines
> L257: This path derives a small PyTorch client image from the published LUPINE client
> L258: image and runs the `microgpt_train` test against a remote GPU. It is

## 星数曲线

```mermaid
xychart-beta
    title "lupinemachines/lupine 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2478 --> 2491
    line [2479, 2481, 2482, 2483, 2484, 2483, 2484, 2486, 2487, 2490, 2489, 2489]
```

2026-12-03 2,479 → 2027-01-02 2,489（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `aaf6a55485cb` · [字段定义](../../DATASET.md)*
