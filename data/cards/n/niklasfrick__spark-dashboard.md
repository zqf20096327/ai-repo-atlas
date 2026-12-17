# niklasfrick/spark-dashboard

⭐ 147 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**Linux NVIDIA GPU 与 LLM 推理引擎的实时监控仪表盘**

Rust 后端每 500ms 经 NVML/sysinfo/procfs 采集 GPU、CPU、内存、磁盘、网络指标，同时通过 Prometheus 指标轮询 vLLM、SGLang、llama.cpp 等推理引擎的吞吐、延迟、KV 缓存等统计，经 WebSocket 流式推送到 React 前端。面板可自由拖拽排版、按页面保存于服务端，支持墙面大屏 URL、引擎轮播与多引擎并排监控。面向在 Linux 主机上运行 NVIDIA GPU 推理服务的运维与开发者；Ollama 仅显示状态与已加载模型，无指标面板。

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

- 硬件指标 500ms 采样：GPU 利用率/温度/功耗、节流事件、CPU 每核热力图
- 引擎指标：tokens/s、首 token 延迟、队列、KV 缓存命中率、SLO Goodput
- 经进程扫描与 Docker API 自动发现多个推理引擎实例
- 面板可自由排版，页面按 URL 保存于服务端并跨重启保留

## 适用场景

- 监控 DGX Spark、GPU 工作站或云 VM 上的硬件与推理负载
- 同时观察一台主机上并排运行的多个 vLLM 引擎实例
- 把仪表盘页面投到墙面大屏并自动轮换引擎视图

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time hardware and LLM inference monitoring for Linux systems with NVIDIA
> L6: A Rust backend collects GPU, CPU, memory, disk, and network metrics alongside
> L84: **LLM Engine Monitoring** (vLLM, SGLang, llama.cpp, infernix, Hibana, Basalt, TensorRT-LLM and TensorFold via Prome

## 星数曲线

```mermaid
xychart-beta
    title "niklasfrick/spark-dashboard 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 142 --> 148
    line [143, 144, 145, 146, 147, 147]
```

2026-11-18 143 → 2026-12-17 147（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `980ebe590de9` · [字段定义](../../DATASET.md)*
