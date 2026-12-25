# SouthpawIN/turbofit

⭐ 141 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SouthpawIN/turbofit) · 个人维护

**为 Hermes Agent 提供本地推理的自适应模型供给插件**

TurboFit 是 Hermes Agent 的本地推理 provider：扫描本机硬件，按"适配梯"自动选择并下载能装下的模型，常驻运行并在 GPU 压力出现时逐级让出（上下文→模型档位→整模型），压力消失后自动恢复。核心机制包括多引擎协调（llama.cpp/vLLM/Strata 等运行时）、fallback chain 可由用户自定义、Tailscale Serve 默认发布节点端点、以及按实测吞吐排布的上下文阶梯（64K 至 1M）。以 Hermes 插件形式安装，也支持源码方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描硬件自动选型并常驻，压力出现时逐级退避、空闲时自动恢复
- 多引擎协调：llama.cpp、vLLM、Strata、媒体运行时，非单一 wrapper
- fallback chain 支持 JSON 自定义，可指向本机模型或其它 TurboFit 节点
- 上下文阶梯按实测样本排布，冷启动吞吐单独记录为 cold_tps

## 适用场景

- 在 Hermes Agent 中接入本地模型推理而无需手动调参
- 让本地 LLM 与游戏/渲染等 GPU 任务共存并自动切换
- 组建多机共享模型服务的 tailnet 节点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: TurboFit is a first-class Hermes Agent provider for local inference. Install it, pick `auto`, and stop thinking abou
> L9: It is not a llama.cpp wrapper. TurboFit is a **multi-engine coordinator**: one catalog, one fit ladder, one gateway,

## 星数曲线

```mermaid
xychart-beta
    title "SouthpawIN/turbofit 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-25"]
    y-axis "stars" 129 --> 142
    line [130, 133, 134, 135, 136, 137, 138, 139, 140, 141, 141]
```

2026-11-26 130 → 2026-12-25 141（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `1e96f0bfb28a` · [字段定义](../../DATASET.md)*
