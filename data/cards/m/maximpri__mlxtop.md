# maximpri/mlxtop

⭐ 160 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理引擎的跨平台监控 TUI：看内存/GPU/吞吐瓶颈**

一个面向本地 LLM 推理的系统监控工具，通过进程发现并读取引擎本地 API，同时采集机器侧指标（内存压力、压缩、换页、GPU 负载与功耗）与引擎侧指标（tokens/s、prefill 进度、队列、缓存复用），给出单行健康判定与按耗时排序的瓶颈清单。以 Rust 编写，单二进制运行无需 sudo，支持 brew/脚本安装与 cargo 源码构建；提供 JSON 快照、stream、/metrics 等导出方式接入 Prometheus/Grafana。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 17 个推理引擎（Ollama、llama.cpp、vLLM、LM Studio、oMLX 等）的本地 API
- 单二进制覆盖 macOS/Linux/Windows，支持 Apple、NVIDIA、AMD GPU，无需 sudo
- 引擎速度从引擎本身读取，非由 CPU/GPU 使用率估算
- mlxtop serve 暴露 /metrics 等端点，可对接 Prometheus/Grafana/OpenTelemetry

## 适用场景

- 本地跑模型变慢时，判断是内存不足、换页还是 GPU 打满
- 同时多个客户端会话使用模型时观察各自速度与队列堆积
- 把推理指标导出 JSON 或 Prometheus 做脚本与仪表盘监控

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: mlxtop is one monitor for local inference wherever you run it: Apple Silicon
> L183: mlxtop finds a running engine by its process and reads its local API. The

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 133 --> 162
    line [135, 147, 149, 150, 151, 152, 153, 155, 156, 157, 159, 160, 160]
```

2026-11-07 135 → 2026-12-07 160（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a1eeb12f1d85` · [字段定义](../../DATASET.md)*
