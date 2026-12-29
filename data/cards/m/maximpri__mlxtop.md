# maximpri/mlxtop

⭐ 170 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理的性能监控终端工具，定位变慢原因**

面向本地推理的终端监控工具：读取 Ollama、LM Studio、llama.cpp、vLLM、MLX 等 17 个引擎的本地 API，在同一界面显示内存、分页、GPU 负载与 tokens/s，并给出瓶颈判定（分页、首 token 等待、GPU 限制等）。对不输出运行中指标的场景提供 mlxtop proxy 本地透传代理来计数。单二进制，无需 sudo 与账号，数据留在本机；提供 Advisor 视图按量化/上下文/KV cache 组合评估模型能否放下。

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

- 读取 17 个本地推理引擎的进程与本地 API，展示速度、队列、缓存复用等指标
- 一行判定当前瓶颈（健康/重分页/首 token 等待等）并追踪变化原因
- Advisor 视图按量化×上下文×KV cache 表格化评估可运行配置
- mlxtop proxy 本地透传代理为静默引擎补齐实时速度与队列数据

## 适用场景

- 排查本地模型变慢是内存不足、系统分页还是 GPU 打满
- 判断某个量化与上下文窗口组合能否装进当前机器
- 多个 agent 共用一个模型时观察请求间的速度分摊

## 场景标签

 · 领域:LLM 基础设施/监控诊断

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L183: mlxtop finds a running engine by its process and reads its local API. The

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 155 --> 171
    line [156, 157, 159, 160, 162, 163, 164, 165, 166, 167, 168, 169, 170, 170]
```

2026-11-30 156 → 2026-12-29 170（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `95c6234d69d3` · [字段定义](../../DATASET.md)*
