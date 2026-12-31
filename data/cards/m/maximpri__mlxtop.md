# maximpri/mlxtop

⭐ 173 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理监控工具：定位速度慢的原因**

面向本地推理的终端监控工具，以 top 形式显示内存、分页、GPU 负载与引擎的 tokens/s，并用一行判定给出瓶颈原因。通过进程发现运行中的引擎并读取其本地 API，支持 macOS/Linux/Windows 上的 17 种引擎；对不报告实时指标的引擎提供 mlxtop proxy 透传代理统计 token 数。单二进制、无需 sudo、提示词不离开本机；另有 Advisor 视图按量化/上下文/KV cache 模拟模型是否装得下。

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

- 读取 Ollama、LM Studio、llama.cpp、vLLM、MLX 等 17 种引擎的本地 API
- 显示内存、分页、GPU 负载/功率/温度与实时 tokens/s，并给出瓶颈判定
- mlxtop proxy 透传代理为静默引擎补齐实时速度与队列数据
- Advisor 视图模拟量化×上下文×KV cache 在本机的可行配置

## 适用场景

- 排查本地模型为什么变慢（内存不足、系统换页、GPU 打满）
- 评估当前机器能否装下某模型及可调参数
- 观察多个 agent 共享一个模型时各请求的速度
- 检查前缀缓存/KV cache 是否命中

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L191: mlxtop finds a running engine by its process and reads its local API. The

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 156 --> 174
    line [157, 159, 160, 162, 163, 164, 165, 166, 167, 168, 169, 170, 172, 173]
```

2026-12-02 157 → 2026-12-31 173（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `45cabf079517` · [字段定义](../../DATASET.md)*
