# bambash/spork

⭐ 3 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bambash/spork) · [官网](https://rtxspork.com/) · 个人维护

**在 RTX Spark/Blackwell 上运行 Basalt 引擎的本地推理服务器**

Spork 是一个本地 LLM 推理服务管理工具：运行 Basalt 引擎，按需加载模型（首个请求触发），在 30 秒内结束回复时自动换出以腾出显存，可固定常驻模型；对外提供 OpenAI 与 Anthropic 两种 API。可安装更新引擎（RTX Spark 上还支持 llama.cpp 与 vLLM）、从 Hugging Face 下载模型、检查机器环境（Doctor），并配置多个编码 Agent。目标平台为 Windows 11 on Arm 的 RTX Spark 与 Linux x86-64 + RTX Blackwell（含 WSL2）。处于 Alpha 阶段，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按需加载与自动换出模型，支持固定常驻
- 对外提供 OpenAI 与 Anthropic 两种 API
- RTX Spark 上可同时运行 Basalt、llama.cpp 与 vLLM 引擎
- Doctor 工具检查机器环境并解释发现

## 适用场景

- 在 RTX Spark 笔记本上本地跑 LLM 并给编码 Agent 提供 API
- 在多模型间自动切换以适应不同请求
- 检查机器环境是否能跑本地推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Spork runs the Basalt engine, loads models on demand,
> L8: and serves them over the OpenAI and Anthropic APIs. RTX Spark with Windows 11
> L22:  vLLM.

## 星数曲线

```mermaid
xychart-beta
    title "bambash/spork 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1568ec49295b` · [字段定义](../../DATASET.md)*
