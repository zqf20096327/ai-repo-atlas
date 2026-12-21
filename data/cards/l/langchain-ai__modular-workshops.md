# langchain-ai/modular-workshops

⭐ 19 · Jupyter Notebook · 推送 2026-12-15 · [GitHub](https://github.com/langchain-ai/modular-workshops) · 组织维护

**LangChain/LangGraph/Deep Agents 动手式培训教程集**

langchain-ai 官方维护的动手教程仓库，是 LangChain Academy 的精简版，设计为在 LangChain 工程师带领下的一次性培训（workshop）材料。共 9 个模块，覆盖：部署 Managed Agents、LangSmith Sandboxes 沙箱运行代码、Tool Gateway 工具身份与权限策略、Harbor 评估与 CI/CD 门禁、生产监控与成本面板、数据保护与治理（PII 掩码/LLM Gateway 策略/审计日志）、以及 Engine 从生产 trace 诊断问题并提 GitHub PR。依赖 Jupyter notebook 运行，需 OpenAI 与 LangSmith API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个模块覆盖从本地 agent 到生产部署、监控、评估、治理的完整流程
- 统一通过 utils/models.py 一行切换模型 provider，支持 LangSmith Gateway 路由
- 数据保护模块提供 PII 掩码/哈希、访问控制、审计日志等治理实验
- 含 Harbor 评估任务与 evals/gate.py 的 CI/CD pass/fail 门禁

## 适用场景

- 在 LangChain 工程师引导的培训会中动手学习 LangChain/LangGraph
- 自学 agent 的沙箱执行、工具权限与评估实践
- 了解企业级 agent 的数据保护、治理与生产监控方案

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains hands-on tutorials for learning LangChain, LangGraph, and Deep Agents.
> L5: This is a condensed version of LangChain Academy, intended to be run in a session with a LangChain engineer. If you'

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/modular-workshops 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-18", "2026-12-21"]
    y-axis "stars" 14 --> 20
    line [15, 18, 19, 19]
```

2026-11-22 15 → 2026-12-21 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ef9ee2107945` · [字段定义](../../DATASET.md)*
