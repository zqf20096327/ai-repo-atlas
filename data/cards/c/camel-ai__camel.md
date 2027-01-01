# camel-ai/camel

⭐ 18,176 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/camel-ai/camel) · [官网](https://docs.camel-ai.org/)

**多智能体系统研究框架：构建、模拟并评估大规模 agent 社会**

面向多智能体系统研究的开源框架与社区，定位为探索 agent 规模化规律。框架模块覆盖 agent 架构、多智能体协作社会、合成数据生成、记忆与存储、检索/RAG 组件、基准评测与解释器等。设计目标包括可演化（支持可验证奖励强化学习或监督学习驱动）、可扩展（支持百万级 agent）、有状态记忆与 Code-as-Prompt。通过 PyPI 安装，附文档、Cookbooks、Google Colab 示例及多项研究子项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 6.0 天,年发版 43,233 位贡献者
- 涨星:近 1 天 **+16**(自 20261016 起算)
- 安装:pypi 包 `camel-ai` 月下载 42,975
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- 多智能体系统构建框架，模块覆盖 agents、societies、datagen、memory、RAG、benchmarks
- 设计支持百万级 agent 的可扩展模拟与有状态记忆
- 内置 CoT、Self-Instruct 等合成数据生成工具，数据托管于 Hugging Face
- 提供 Role Playing、Workforce 等多智能体协作模式与多基准评测支持

## 适用场景

- 研究多智能体协作行为与规模化规律
- 生成结构化合成数据用于模型微调
- 构建多 agent 协作的任务自动化流水线
- 搭建基于 RAG 的 agent 应用

## 场景标签

`多智能体` `Agent 框架` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L32:  🐫 CAMEL is an open-source community dedicated to finding the scaling laws of agents. We believe that studying thes
> L218: |Module|Description|
> L231: |**Runtime**|Execution environment and process management.|

## 星数曲线

```mermaid
xychart-beta
    title "camel-ai/camel 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18075 --> 18185
    line [18088, 18086, 18084, 18088, 18092, 18102, 18108, 18109, 18111, 18112, 18118, 18125, 18134, 18139, 18143, 18146, 18151, 18156, 18160, 18163, 18165, 18167, 18175, 18174, 18176]
```

2026-12-03 18,088 → 2027-01-01 18,176（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e3fccafaf12a` · [字段定义](../../DATASET.md)*
