# maximpri/mlxtop

⭐ 166 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理监控工具：定位慢的原因**

类 top 的终端仪表盘，读取 Ollama、LM Studio、llama.cpp、vLLM、MLX 等 17 个本地推理引擎的本地 API，将内存压力、换页、GPU 负载与引擎自身的 tokens/s 并排显示，输出一行健康判定与瓶颈说明。支持多会话/Agent 共享模型时的逐会话行、首 token 等待时间与 KV 缓存展示；对安静引擎提供本机代理模式采集速度计数。单二进制、无需 sudo，数据留在本机。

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

- 读取 17 个推理引擎的本地 API，显示 tokens/s、队列与缓存
- 内存/GPU/换页与引擎指标同屏，输出瓶颈判定与修改建议
- 代理模式为本机回环转发，仅保留计数不存储对话
- JSON 导出、Prometheus/Grafana 端点与录制回放

## 适用场景

- 排查本地模型为什么变慢（内存不足、换页、GPU 满载）
- 监控多个 Agent 会话共享一个模型时的排队与首 token 延迟
- 把推理指标接入 Prometheus/Grafana 或自建脚本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L147: ## Supported inference engines
> L175: mlxtop monitors one server at a time and finds its port from the engine's

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 150 --> 167
    line [151, 152, 153, 155, 156, 157, 159, 160, 162, 163, 164, 165, 166, 166]
```

2026-11-19 151 → 2026-12-18 166（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `09cd3b4eb0c0` · [字段定义](../../DATASET.md)*
