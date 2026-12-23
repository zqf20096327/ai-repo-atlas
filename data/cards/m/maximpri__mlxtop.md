# maximpri/mlxtop

⭐ 167 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理慢因诊断工具：内存/换页/GPU 与速度同屏**

面向本地推理的终端监控工具，以 top 形式将机器的内存、换页、GPU 负载与引擎自身的 tokens/s 同屏展示，并给出限制原因的一行判定与按耗时排序的问题清单。支持 17 个引擎（macOS/Linux/Windows），提供 Advisor 量化/上下文/KV cache 适配表、代理模式为不报数据的引擎计数请求、--once JSON 导出。单二进制、无需 sudo，提示不出本机。macOS 需 Apple Silicon（11+），Intel Mac 不支持。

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

- 读取 17 个本地推理引擎的本地 API，展示内存/换页/GPU 与 tokens/s
- Advisor 视图按模型给出 quant×context×KV cache 适配表并实时调参
- mlxtop proxy 透传代理为静默引擎补充实时速度与 token 计数
- 支持 --once JSON 快照导出，可集成到脚本与 agent

## 适用场景

- 诊断本地模型首次 token 等待过长或生成变慢的原因
- 判断某个量化与上下文配置能否装进本机内存
- 多个 agent 共用一个模型时对比整体与单请求速度

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L161: mlxtop finds a running engine by its process and reads its local API. The

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23"]
    y-axis "stars" 152 --> 168
    line [153, 155, 156, 157, 159, 160, 162, 163, 164, 165, 166, 167, 167]
```

2026-11-24 153 → 2026-12-23 167（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5b631f9af386` · [字段定义](../../DATASET.md)*
