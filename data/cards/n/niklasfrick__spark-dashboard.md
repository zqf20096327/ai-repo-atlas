# niklasfrick/spark-dashboard

⭐ 151 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**面向 Linux/NVIDIA 主机的硬件与 LLM 推理实时监控面板**

Rust 后端以 500ms 采样收集 GPU/CPU/内存/磁盘/网络指标，并通过 Prometheus 指标读取 vLLM、SGLang、llama.cpp 等推理引擎的吞吐、首 token 延迟、KV 缓存利用率等统计，经 WebSocket 流式推送至 React 前端。面板布局由用户自行拖拽编排、保存在服务端；支持多引擎自动发现（进程扫描与 Docker API）、多命名页面与壁挂展示轮播。以 systemd 服务或 Docker 部署，开发在 DGX Spark 上进行，也可运行于任意装 NVIDIA 驱动的 Linux 主机。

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

- 500ms 采样硬件指标：GPU 利用率/温度/功耗/风扇及降频事件检测
- 读取 vLLM/SGLang/llama.cpp 等 9 种引擎的 Prometheus 推理指标（吞吐、延迟、KV 缓存）
- 进程扫描与 Docker API 自动发现多引擎实例，面板可锁定具体引擎
- 可拖拽编排面板、命名页面存于服务端、支持手机与壁挂轮播

## 适用场景

- 监控运行 vLLM/SGLang 的推理主机 GPU 与吞吐指标
- 在单机上并排对比多个推理引擎的延迟与缓存表现
- 把训练/推理监控页投到壁挂大屏轮播展示

## 场景标签

 · 领域:LLM 基础设施/可观测性

## 证据(README 行号)

> L3: Real-time hardware and LLM inference monitoring for Linux systems with NVIDIA
> L6: A Rust backend collects GPU, CPU, memory, disk, and network metrics alongside
> L84: **LLM Engine Monitoring** (vLLM, SGLang, llama.cpp, infernix, Hibana, Basalt, TensorRT-LLM, TensorFold and DGPP via

## 星数曲线

```mermaid
xychart-beta
    title "niklasfrick/spark-dashboard 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 143 --> 152
    line [144, 145, 146, 147, 149, 150, 151, 151]
```

2026-11-24 144 → 2026-12-23 151（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `60318c85450d` · [字段定义](../../DATASET.md)*
