# maximpri/mlxtop

⭐ 167 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理监控工具：定位模型变慢的资源瓶颈**

面向本地推理引擎的类 top 终端监控工具：读取 Ollama、LM Studio、llama.cpp、vLLM、MLX 等 17 个引擎的本地 API，将内存压力、换页、GPU 负载与引擎自身的 tokens/s 并排展示，并给出瓶颈判定。支持 KV 缓存命中分析、请求队列/首 token 等待观测、量化与上下文参数的 Advisor 建议表，对安静引擎提供本机代理模式统计实时速度。单二进制、无需 sudo，支持 JSON 导出与 Prometheus/Grafana 集成。macOS 限 Apple Silicon。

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

- 内存、换页、GPU 与 tokens/s 同屏对照，一行给出瓶颈判定
- Advisor 视图按量化×上下文×KV 缓存给出适配表并可实时调参
- 代理模式为本机透传计数，不存储或转发 prompts
- 支持 --once --json、stream、/metrics 等导出方式

## 适用场景

- 本地跑模型变慢时排查是内存不足、换页还是 GPU 饱和
- 多个 agent 共用一个模型时观察各请求速度与队列
- 为已加载模型挑选可放下的量化与上下文配置

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L160: mlxtop finds a running engine by its process and reads its local API. The
> L276: |`mlxtop serve`|`/metrics`, `/snapshot` and `/health` on `127.0.0.1:10063`, loopback only|Prometheus, Grafana, the

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 150 --> 168
    line [151, 152, 153, 155, 156, 157, 159, 160, 162, 163, 164, 165, 166, 167, 167]
```

2026-11-21 151 → 2026-12-20 167（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c8f7e5dbebbf` · [字段定义](../../DATASET.md)*
