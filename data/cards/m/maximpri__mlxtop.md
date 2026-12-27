# maximpri/mlxtop

⭐ 170 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理慢因诊断工具：内存/GPU/令牌速率一览**

mlxtop 是一个本地推理监控终端工具，读取 17 种推理引擎的本地 API，将内存、分页、GPU 负载/温度/功耗与引擎自身的 tokens/s 放在同一屏幕，并给出瓶颈判定文本。单二进制、无需 sudo 与账号、数据留在本机；提供 Advisor 量化/上下文/KV 缓存适配表、KV 缓存命中率面板、`--once` 文本报告模式，以及针对不吐实时指标的引擎的本机代理模式。支持 macOS/Linux/Windows，MIT 许可。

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

- 读取 17 种本地推理引擎的本地 API 并展示其 tokens/s
- 单行瓶颈判定：分页、显存不足、GPU 饱和等
- Advisor 面板给出量化/上下文/KV 缓存在本机的适配组合
- 代理模式为 Ollama/LM Studio 等引擎补齐实时速率数据

## 适用场景

- 诊断本地模型为何变慢（换页/显存/GPU 限速）
- 判断某个模型能否装进本机内存、能推多大上下文
- 多 agent 共用模型时观察各请求速度与排队情况
- 通过 SSH 输出文本报告做无界面巡检

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L183: mlxtop finds a running engine by its process and reads its local API. The

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 155 --> 170
    line [156, 157, 159, 160, 162, 163, 164, 165, 166, 167, 168, 169, 169]
```

2026-11-28 156 → 2026-12-27 169（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `efa385c4591d` · [字段定义](../../DATASET.md)*
