# niklasfrick/spark-dashboard

⭐ 151 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**监控 NVIDIA GPU 硬件与 LLM 推理引擎指标的实时仪表盘**

面向 Linux + NVIDIA GPU 主机的实时监控工具：Rust 后端每 500ms 经 NVML、sysinfo、procfs 采集 GPU/CPU/内存/磁盘/网络指标，并通过 Prometheus 指标读取 vLLM、SGLang、llama.cpp 等推理引擎的吞吐、延迟、KV 缓存等统计数据，经 WebSocket 流式推送到 React 前端。支持多引擎自动发现（进程扫描与 Docker API）、可自定义面板布局、命名页面与墙显轮播，面板布局保存在服务端并在重启后保留。安装方式为 cargo 或源码编译，也可用 Docker 运行；Ollama 仅显示状态与已加载模型，无指标面板。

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

- 500ms 采样 GPU/CPU/内存/磁盘/网络指标，经 WebSocket 流式输出
- 读取 vLLM/SGLang/llama.cpp/TensorRT-LLM 等引擎的吞吐、延迟、KV 缓存、SLO Goodput 指标
- 经进程扫描与 Docker API 自动发现推理引擎，支持多引擎并列监控
- 可自由编辑的面板布局，命名页面、墙显 URL 与引擎轮播

## 适用场景

- 在一台或多台 GPU 主机上集中查看推理引擎的吞吐与延迟
- 监控 DGX Spark 等设备的 GPU 温度、功耗与降频事件
- 在墙面显示器上轮播展示各模型的运行状态

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time hardware and LLM inference monitoring for Linux systems with NVIDIA
> L6: A Rust backend collects GPU, CPU, memory, disk, and network metrics alongside
> L8: statistics (plus status and loaded models for Ollama) and streams them over WebSocket to
> L84: **LLM Engine Monitoring** (vLLM, SGLang, llama.cpp, infernix, Hibana, Basalt, TensorRT-LLM, TensorFold and DGPP via

## 星数曲线

```mermaid
xychart-beta
    title "niklasfrick/spark-dashboard 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 143 --> 152
    line [144, 145, 146, 147, 149, 150, 151, 151]
```

2026-11-27 144 → 2026-12-26 151（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b3ee1342f649` · [字段定义](../../DATASET.md)*
