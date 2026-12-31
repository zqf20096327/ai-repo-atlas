# niklasfrick/spark-dashboard

⭐ 151 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/niklasfrick/spark-dashboard) · 个人维护

**NVIDIA GPU 与 LLM 推理引擎指标的实时监控面板**

Rust 后端经 NVML、sysinfo、procfs 每 500ms 采集 GPU/CPU/内存/磁盘/网络指标，并通过 Prometheus 端点轮询 vLLM、SGLang、llama.cpp 等推理引擎的吞吐、首 token 延迟、KV 缓存利用率等统计，经 WebSocket 流式推送到 React 前端仪表盘。面板布局可自由拖拽编辑、按页保存于服务端，支持多引擎自动发现（进程扫描与 Docker API）、告警阈值、15 分钟滚动历史与墙显/公共只读页。Ollama 仅显示状态与已加载模型，无指标面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 硬件指标（GPU 利用率/温度/功耗/节流事件）与 LLM 引擎指标统一采集
- 每 500ms 采样，经 WebSocket 推送，保留 15 分钟滚动历史
- 多引擎并行监控，进程扫描与 Docker API 自动发现
- 面板自由编排、命名页面、告警头栏与公共只读仪表盘

## 适用场景

- 监控推理服务器上多个引擎的吞吐与延迟
- 排查 GPU 温度/功耗/节流等硬件异常
- 在墙面大屏展示训练或推理运行状态

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Real-time hardware and LLM inference monitoring for Linux systems with NVIDIA
> L6: A Rust backend collects GPU, CPU, memory, disk, and network metrics alongside
> L87: **LLM Engine Monitoring** (vLLM, SGLang, llama.cpp, infernix, Hibana, Basalt, TensorRT-LLM, TensorFold and DGPP via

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4cfaa612f60b` · [字段定义](../../DATASET.md)*
