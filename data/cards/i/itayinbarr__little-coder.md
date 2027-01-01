# itayinbarr/little-coder

⭐ 2,793 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/itayinbarr/little-coder) · [官网](https://itayinbarr.github.io/little-coder/) · 个人维护

**为本地小模型调优的终端编码 Agent**

little-coder 是面向小型本地模型的终端编码 Agent，在 pi 之上叠加约 30 个扩展、30 个技能 markdown 文件与 Python 基准测试 harness。提供 Plan Mode（子 Agent 研究并生成计划）、Deep Research、dispatch 子 Agent、后台任务、分阶段模型选择、缓存命中状态行等功能。默认模型为本地 llama.cpp 服务上的 Qwen 模型，也支持 Anthropic/OpenAI/Ollama/LM Studio。通过 npm 或安装脚本分发，需 Node.js 22.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对小本地模型调优的 Agent 扩展集与约 7k token 冷启动上下文
- Plan Mode 与 /implement 分离规划与执行，支持分阶段选模型
- dispatch 只读子 Agent 可并行研究并汇报，不污染主会话
- 状态行显示缓存命中率、上下文用量与自动压缩状态

## 适用场景

- 在没有 GPU 集群的笔记本上运行本地模型写代码
- 让小模型按计划模式先研究再实施改动
- 对小型编码模型在 Aider Polyglot 等基准上跑测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A coding agent tuned for small local models, built on top of pi.**
> L13: little-coder is **pi + 30-odd extensions + 30 skill markdown files + a Python benchmark harness**. It doesn't fork 
> L50: little-coder --model llamacpp/qwen4-35b-a3b     # or name one explicitly

## 星数曲线

```mermaid
xychart-beta
    title "itayinbarr/little-coder 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2743 --> 2797
    line [2747, 2748, 2750, 2751, 2753, 2757, 2761, 2762, 2765, 2766, 2768, 2771, 2772, 2775, 2778, 2780, 2782, 2783, 2788, 2791, 2793]
```

2026-12-02 2,747 → 2027-01-01 2,793（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `731d63308a36` · [字段定义](../../DATASET.md)*
