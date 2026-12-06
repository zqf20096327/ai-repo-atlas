# niklasfrick/spark-dashboard

⭐ 144 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**为 NVIDIA GPU 主机实时监控硬件与 LLM 推理指标的仪表盘**

以 Rust 后端通过 NVML、sysinfo、procfs 每秒采集 GPU、CPU、内存、磁盘、网络指标，并经 Prometheus 指标读取 vLLM、SGLang、llama.cpp 的推理统计（吞吐、首 token 延迟、队列、KV 缓存等），经 WebSocket 推送到 React 前端。自动发现多推理引擎并支持同屏监控；面板可自由拖拽布局，按页面保存于服务端，适配墙面大屏与 kiosk URL。在 Linux 主机上以 systemd 服务或 Docker 运行。Ollama 仅显示状态与已加载模型，无指标面板。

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

- 采集 GPU/CPU/内存/磁盘/网络指标（1s 轮询，NVML/sysinfo/procfs）
- 经 Prometheus 指标监控 vLLM、SGLang、llama.cpp 的 token 吞吐与延迟
- 通过进程扫描与 Docker API 自动发现多推理引擎并支持面板固定
- 面板可自由拖拽布局，命名页面存于服务端，支持墙面大屏轮换

## 适用场景

- 在 GPU 服务器上集中观察硬件利用率与温度功耗
- 监控 vLLM/SGLang/llama.cpp 推理服务的吞吐与延迟指标
- 在墙面大屏展示多引擎与训练负载的实时仪表

## 场景标签

 · 领域:可观测性/基础设施监控

## 证据(README 行号)

> L6: A Rust backend collects GPU, CPU, memory, disk, and network metrics alongside
> L83: **LLM Engine Monitoring** (vLLM, SGLang and llama.cpp via Prometheus metrics)
> L88: - Automatic engine discovery via process scan and Docker API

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `82d05973547c` · [字段定义](../../DATASET.md)*
