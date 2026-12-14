# niklasfrick/spark-dashboard

⭐ 147 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**面向 Linux/NVIDIA GPU 主机的实时硬件与 LLM 推理监控仪表盘**

由 Rust 后端经 NVML/sysinfo/procfs 以 1 秒轮询采集 GPU、CPU、内存、磁盘与网络指标，并通过 Prometheus 端点与进程扫描/Docker API 自动发现 vLLM、SGLang、llama.cpp 等推理引擎，采集 tokens/s、首 token 延迟、KV 缓存利用率、SLO Goodput 等指标，经 WebSocket 推送至 React 前端。仪表盘支持自由拖拽面板、多页面命名 URL、多引擎并列监控与墙面显示屏轮换。以 systemd 服务或 Docker 容器部署；Ollama 仅显示状态与已加载模型（无服务端指标可绘）。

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

- 1 秒轮询采集 GPU 利用率、温度、功耗、风扇与 PCIe 吞吐，含热节流等事件检测
- 自动发现并监控 vLLM/SGLang/llama.cpp 等引擎，输出 TTFT、inter-token 延迟、KV 缓存、SLO Goodput
- 可自由拖拽布局的仪表盘：多命名页面、面板钉定引擎、墙面屏引擎轮换
- cargo/crates.io、源码脚本、Docker 镜像与 Compose 多种部署路径

## 适用场景

- 监控 GPU 服务器上同时运行的多个 vLLM 推理进程的吞吐与延迟
- 排查 GPU 热节流、功耗限制等硬件事件
- 在训练/推理主机上搭建共享的实时健康看板与墙面显示

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time hardware and LLM inference monitoring for Linux systems with NVIDIA
> L6: A Rust backend collects GPU, CPU, memory, disk, and network metrics alongside
> L83: **LLM Engine Monitoring** (vLLM, SGLang, llama.cpp, infernix and Hibana via Prometheus metrics)

## 星数曲线

```mermaid
xychart-beta
    title "niklasfrick/spark-dashboard 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-20", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 142 --> 148
    line [143, 144, 145, 146, 147, 147]
```

2026-11-15 143 → 2026-12-14 147（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `75f277c7073a` · [字段定义](../../DATASET.md)*
