# maximpri/mlxtop

⭐ 174 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理性能监控 TUI：定位变慢原因**

一个面向本地 LLM 的终端监控工具（top 类），检测并监控 17 种推理引擎（llama.cpp、vLLM、Ollama、LM Studio、MLX-LM 等），展示 token 速率、GPU 负载、内存压力与 paging，支持按键排序瓶颈、对比两个时刻。通过代理模式测量 Ollama/LM Studio 的单请求读数；Advisor 按近期请求对比上下文长度、slot 数与 KV cache 精度的配置方案。提供 JSON 导出、Prometheus 指标与离线回放，macOS/Linux/Windows 提供安装包或脚本，无需管理员权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测并监控 17 种本地推理引擎的 token 速率、队列与缓存
- 代理模式测得 Ollama/LM Studio 等引擎的逐请求读数
- Advisor 对比上下文长度、slot 数与 KV 精度的配置方案
- JSON 快照、stream、Prometheus 指标与录制回放导出

## 适用场景

- 排查本地推理为何变慢：对比 token 速率、GPU 与 swap 变化
- 定位 agent 请求在哪一环节等待（prompt 增长、缓存、工具耗时）
- 基准测试多个本地 OpenAI 兼容端点的配置方案
- 通过 Prometheus 指标接入既有监控体系

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **top for your local LLM**
> L69: mlxtop detects local servers and monitors one at a time. Press `5` to switch

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 158 --> 175
    line [159, 160, 162, 163, 164, 165, 166, 167, 168, 169, 170, 172, 173, 174]
```

2026-12-03 159 → 2027-01-01 174（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `443a2c4a3080` · [字段定义](../../DATASET.md)*
