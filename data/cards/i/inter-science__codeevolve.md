# inter-science/codeevolve

⭐ 164 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/inter-science/codeevolve) · [官网](https://arxiv.org/abs/2510.14150) · 组织维护

**开源演化编码 agent：用 LLM+进化算法发现与优化算法**

CodeEvolve 是一个将大语言模型与进化算法结合的开源框架，用于自动化代码合成与算法发现。核心机制包括：岛屿式遗传算法（多种群独立进化并周期性迁移）、LLM 驱动的变异算子（灵感交叉、元提示探索、深度开发）、可选 MAP-Elites 质量多样性存档，以及沙箱化评估环境（时间/内存限制）。支持多模型加权集成，通过 OpenAI 兼容 API 接入任意端点，也可用本地 Codex CLI 或 Gemini CLI。主要面向元优化、组合优化与计算内核优化任务。部分功能（CPU 绑核、资源限制）依赖 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 岛屿式遗传算法：多种群并行进化，支持环形/星形/全连接等迁移拓扑
- LLM 驱动变异算子：灵感交叉、元提示共进化、基于对话历史的深度精修
- MAP-Elites 质量多样性存档（网格与 CVT 两种特征图）
- 多 LLM 加权集成，兼容任意 OpenAI 兼容端点及本地 CLI

## 适用场景

- 用进化搜索自动发现解决组合优化问题的新算法
- 优化计算内核等程序并按可量化指标自动迭代
- 在有限预算下用开源权重模型做算法发现实验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **An open-source framework that combines large language models with evolutionary algorithms to discover and optimiz
> L50: **OpenAI-Compatible APIs:** Works with any OpenAI-compatible endpoint including vLLM, Ollama, Together AI, and clou
> L226: **Arguments:**

## 星数曲线

```mermaid
xychart-beta
    title "inter-science/codeevolve 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 158 --> 165
    line [159, 160, 161, 162, 163, 164, 164]
```

2026-11-30 159 → 2026-12-29 164（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a79c0f0c4046` · [字段定义](../../DATASET.md)*
