# maximpri/mlxtop

⭐ 165 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理监控工具：定位模型变慢的机器侧原因**

mlxtop 是一个终端仪表盘类监控工具，读取本地推理引擎进程与本地 API，把内存、分页、压缩、GPU 负载/功耗/时钟等机器读数与引擎自身的 tokens/s、队列、缓存复用并排展示，并输出一条判定行指明模型变慢时哪个资源发生了变化。支持 macOS、Linux、Windows，单二进制、无需 sudo、不发数据。限制：一次只监控一个服务器，GPU 活动为整机读数，会话由 prompt 增长推断而非引擎上报。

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

- 并排展示机器读数（内存/分页/GPU）与引擎 tokens/s、队列、缓存
- 判定行命名瓶颈：重分页、首 token 等待、模型部分落 CPU、GPU 满/降频
- 支持 Ollama、LM Studio、llama.cpp、vLLM、MLX 等 17 个引擎
- JSON 导出、stream 输出与 Prometheus/Grafana 集成端点

## 适用场景

- 排查本地模型推理变慢是内存压力、交换还是 GPU 所限
- 判断一个模型能否装进本机内存、何时开始交换
- 观察多个 agent 会话共享同一模型时的排队与首 token 延迟
- 把推理指标接入 Prometheus/Grafana 或脚本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference: memory, paging and the GPU next to the engine's
> L181: mlxtop finds a running engine by its process and reads its local API. The
> L246: Hardware monitors show the machine. mlxtop also reads the inference engine,

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 13 点)"
    x-axis ["2026-11-17", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 150 --> 166
    line [151, 152, 153, 155, 156, 157, 159, 160, 162, 163, 164, 165, 165]
```

2026-11-17 151 → 2026-12-16 165（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6eb1b9d63588` · [字段定义](../../DATASET.md)*
