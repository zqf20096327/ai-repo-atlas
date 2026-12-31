# strands-agents/evals

⭐ 296 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/strands-agents/evals) · [官网](https://strandsagents.com) · 组织维护

**给 AI agent 与 LLM 应用做评测的 Python 框架**

Strands Evals SDK 是面向 AI agent 与 LLM 应用的评测框架，覆盖输出评测、轨迹分析、工具使用评估与多轮交互评测；内置 LLM-as-a-Judge 评估器、类型化量规（基于模型概率的一次调用判定）、OpenTelemetry 轨迹评测、故障注入的混沌测试、失败根因分析、Agent 配置优化搜索与红队对抗测试。附八个子命令的 CLI、本地浏览编辑 UI，以及供编码 agent 读取的 Markdown/JSON 输出接口。以 PyPI 包分发，优化功能需额外 extra。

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

## 能力要点

- 多种评测类型：输出、轨迹、工具使用、多轮交互
- LLM-as-a-Judge 与基于模型概率的类型化量规评分
- 故障注入混沌测试与失败根因诊断
- CLI 与带 token 鉴权的本地实验浏览/编辑 UI

## 适用场景

- 在 CI 中对 agent 实验做 schema 校验并运行评测
- 诊断 agent 会话失败并定位根因
- 红队对抗测试 agent 的安全表现
- 本地浏览、比较与编辑评测实验与报告

## 场景标签

`模型评测` `LLM 可观测性` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L9:  A comprehensive evaluation framework for AI agents and LLM applications.
> L31: Strands Evaluation is a powerful framework for evaluating AI agents and LLM applications. From simple output valida
> L67: Installing `strands-agents-evals` also installs the `strands-evals` console script, a thin wrapper over the Python 

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/evals 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 260 --> 299
    line [263, 268, 270, 273, 274, 276, 278, 279, 280, 283, 284, 285, 287, 288, 289, 293, 295, 296, 296]
```

2026-12-02 263 → 2026-12-31 296（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `224c3cd5974f` · [字段定义](../../DATASET.md)*
