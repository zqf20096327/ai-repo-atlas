# niklasfrick/spark-dashboard

⭐ 151 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**给 Linux + NVIDIA GPU 用户实时监控硬件与 LLM 推理指标**

以 Rust 后端 + React 前端构建的实时监控面板：每 500ms 采样 GPU/CPU/内存/磁盘/网络指标（经 NVML/sysinfo/procfs），并通过 Prometheus 指标轮询 vLLM 等推理引擎，输出吞吐、延迟、KV 缓存利用率等 LLM 指标，经 WebSocket 推送到浏览器。支持自动引擎发现（进程扫描 + Docker API）、可自定义拖拽面板布局、服务器端保存配置、15 分钟滚动历史。运行时需 NVIDIA 驱动，可通过 systemd 服务或 Docker 部署。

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

- 采集 GPU/CPU/内存/磁盘/网络硬件指标（500ms 采样）
- 通过 Prometheus 指标采集 vLLM/SGLang/llama.cpp/TensorRT-LLM 等引擎的吞吐与延迟
- 自动引擎发现：进程扫描与 Docker API 容器识别
- 面板可自由拖拽布置，命名页面与 kiosk 轮播

## 适用场景

- 监控本地或云上 GPU 工作站的硬件状态与温控降频事件
- 观测 vLLM 等推理服务的 token 吞吐、首 token 延迟与队列情况
- 将仪表盘页面投到墙上显示屏做机房健康展示

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time hardware and LLM inference monitoring for Linux systems with NVIDIA
> L6: A Rust backend collects GPU, CPU, memory, disk, and network metrics alongside
> L84: **LLM Engine Monitoring** (vLLM, SGLang, llama.cpp, infernix, Hibana, Basalt, TensorRT-LLM, TensorFold and DGPP via

## 星数曲线

```mermaid
xychart-beta
    title "niklasfrick/spark-dashboard 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-29"]
    y-axis "stars" 143 --> 152
    line [144, 145, 146, 147, 149, 150, 151, 151]
```

2026-11-30 144 → 2026-12-29 151（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `54bb3a1d090f` · [字段定义](../../DATASET.md)*
