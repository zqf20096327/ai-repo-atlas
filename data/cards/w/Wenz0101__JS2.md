# Wenz0101/JS2

⭐ 3 · Python · 推送 2026-12-10 · [GitHub](https://github.com/Wenz0101/JS2) · [官网](https://wenz0101.github.io/JS2/) · 个人维护

**面向 agent LLM 推理的调度代理：联合调度与自适应投机解码**

JS2 是一个语言模型服务调度器，作为 OpenAI 兼容请求的代理，跟踪程序状态，并根据后端负载调整投机解码（SD）。它依据 agent 任务的估计剩余步骤进行联合调度，同时适配投机解码以应对服务负载，缓解 agent LLM 推理中的排队与解码瓶颈。调度器通过 HTTP 连接支持 SD 的 vLLM 或 SGLang 后端（另行维护），提供 --dynamic-sd 按负载阈值自动启用/禁用 SD；仓库含调度器源码、agent 执行 traces 与介绍网站。相关论文见 arXiv:2611.38629。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理 OpenAI 兼容请求并跟踪程序状态
- 根据估计剩余步骤联合调度 agent 任务
- 基于 --sd-switch-threshold 的动态投机解码开关（负载降至阈值 75% 以下重新启用）
- 支持连接 vLLM 或 SGLang 的 SD 后端

## 适用场景

- 为 agentic LLM 工作负载搭建带自适应 SD 的推理服务代理
- 在 vLLM/SGLang 后端上缓解 agent 推理的排队与解码瓶颈
- 复用仓库提供的 agent 执行 traces 做分析

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **An adaptive scheduler for language model serving.** JS2 proxies OpenAI-compatible requests, tracks program state, 
> L13: This repository contains the JS2 scheduler. The modified inference engines are maintained separately:
> L18: SD means speculative decoding. The scheduler connects to an SD-capable backend over HTTP; install and launch the ba

## 星数曲线

```mermaid
xychart-beta
    title "Wenz0101/JS2 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fbaf5c1e0383` · [字段定义](../../DATASET.md)*
