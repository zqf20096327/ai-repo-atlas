# SouthpawIN/turbofit

⭐ 138 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/SouthpawIN/turbofit) · 个人维护

**Hermes Agent 的本地推理插件：按硬件自动选型并驻留模型**

TurboFit 是 Hermes Agent 的本地推理 provider：扫描机器硬件，从目录中挑选能放下的模型下载并驻留，在游戏、渲染等程序需要 GPU 时按 context→模型类→整模型的顺序逐级让出，压力消失后自动恢复。本体是多引擎协调层，实际服务可落在 llama.cpp、vLLM、Strata 等运行时；支持自定义 fallback chain 文件、通过 Tailscale Serve 向 tailnet 发布端点，并提供三表盘仪表盘与 shell/会话命令。含 4 GB 到 48 GB 及纯 RAM 各档实测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描硬件自动挑选、下载并驻留本地模型，GPU 被占用时分级让出
- 多引擎协调：llama.cpp / vLLM / Strata / MLX / ROCm 平台映射
- fallback chain 可自定义文件，支持指向其他 TurboFit 节点 endpoint
- 经 Tailscale Serve 默认向 tailnet 发布，可 publish_tailnet: false 关闭

## 适用场景

- 在本地硬件上为 Hermes Agent 自动配置可运行的模型推理
- 多台机器通过 tailnet 共享彼此的本地模型端点
- 按显存/内存档位选择模型与上下文窗口档（64K–1M 阶梯）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: TurboFit is a first-class Hermes Agent provider for local inference. Install it, pick `auto`, and stop thinking abou
> L9: It is not a llama.cpp wrapper. TurboFit is a **multi-engine coordinator**: one catalog, one fit ladder, one gateway,

## 星数曲线

```mermaid
xychart-beta
    title "SouthpawIN/turbofit 星数(近 14 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 119 --> 139
    line [120, 121, 122, 124, 125, 126, 130, 133, 134, 135, 136, 137, 138, 138]
```

2026-11-12 120 → 2026-12-11 138（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c9e07f09e8bc` · [字段定义](../../DATASET.md)*
