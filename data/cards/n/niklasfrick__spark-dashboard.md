# niklasfrick/spark-dashboard

⭐ 144 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**为 Linux NVIDIA GPU 主机实时监控硬件与 LLM 推理引擎指标**

Rust 后端 + React 前端的实时监控面板：通过 NVML/sysinfo/procfs 以 1 秒轮询采集 GPU、CPU、内存、磁盘、网络指标，同时读取 vLLM、SGLang、llama.cpp、infernix 的 Prometheus 指标（吞吐、延迟、队列、KV 缓存等）及 Ollama 状态，经 WebSocket 推送到前端。面板可自由拖拽编排为多页面，服务端持久化布局，支持墙面展示的引擎轮播。安装方式为 cargo 从源码编译或 Docker 镜像，需 NVIDIA 驱动。Ollama 因无服务端指标仅显示状态与已加载模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 采集 GPU 利用率/温度/功耗/事件（降频、功率限制）与 CPU/内存/磁盘/网络指标
- 读取 vLLM/SGLang/llama.cpp/infernize 推理指标：tokens/s、TTFT、队列、KV 缓存命中率、SLO Goodput
- 通过进程扫描与 Docker API 自动发现推理引擎，支持多引擎并列监控
- 面板自由编排、命名页面、服务端存储、墙面展示引擎轮播

## 适用场景

- 监控 DGX Spark 或云 GPU 主机上的推理服务性能
- 同时对比一台主机上运行的多个 vLLM 引擎
- 在训练或推理时观察 GPU 温度、功耗与降频事件
- 为机房墙面屏幕配置自轮播的监控页面

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time hardware and LLM inference monitoring for Linux systems with NVIDIA
> L6: A Rust backend collects GPU, CPU, memory, disk, and network metrics alongside
> L83: **LLM Engine Monitoring** (vLLM, SGLang, llama.cpp and infernix via Prometheus metrics)

## 星数曲线

```mermaid
xychart-beta
    title "niklasfrick/spark-dashboard 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-20", "2026-12-06"]
    y-axis "stars" 138 --> 145
    line [139, 142, 143, 144, 144]
```

2026-11-06 139 → 2026-12-06 144（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bf783e1f5cfe` · [字段定义](../../DATASET.md)*
