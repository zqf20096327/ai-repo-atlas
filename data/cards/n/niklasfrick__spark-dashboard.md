# niklasfrick/spark-dashboard

⭐ 151 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**面向 Linux + NVIDIA GPU 主机的实时硬件与 LLM 推理监控面板**

Rust 后端每 500 ms 采样 GPU/CPU/内存/磁盘/网络指标（NVML、sysinfo、procfs），同时轮询 vLLM、SGLang、llama.cpp 等推理引擎的 Prometheus 指标，经 WebSocket 流式推送到可自排版的 React 前端面板；支持多引擎自动发现（进程扫描与 Docker API）、Ollama 状态与已加载模型展示、15 分钟滚动历史、服务端保存布局与告警头。安装需 Linux 主机加 NVIDIA 驱动，cargo 从源码编译或以 Docker/Compose 运行。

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

- NVML/procfs 硬件指标 500ms 采样与 GPU 事件检测（热节流、功率制动）
- vLLM/SGLang/llama.cpp 等引擎的 tokens/s、TTFT、KV 缓存利用率等指标
- 自定义面板布局：多种图表类型、命名页面 URL、墙显引擎轮播
- 通过进程扫描与 Docker API 自动发现多引擎

## 适用场景

- 监控推理服务器上的吞吐、延迟与队列状况
- 跟踪 GPU 温度功耗与节流事件
- 墙显大屏分别展示训练视图与空闲健康视图

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time hardware and LLM inference monitoring for Linux systems with NVIDIA
> L7: vLLM, SGLang, llama.cpp, infernix, Hibana, Basalt, TensorRT-LLM, TensorFold and DGPP engine

## 星数曲线

```mermaid
xychart-beta
    title "niklasfrick/spark-dashboard 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-31"]
    y-axis "stars" 143 --> 152
    line [144, 145, 146, 147, 149, 150, 151, 151]
```

2026-12-02 144 → 2026-12-31 151（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eb9fe07bd07f` · [字段定义](../../DATASET.md)*
