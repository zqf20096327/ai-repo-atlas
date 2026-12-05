# strands-agents/evals

⭐ 273 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/strands-agents/evals) · [官网](https://strandsagents.com) · 组织维护

**面向 AI Agent 与 LLM 应用的评测 SDK：量化、诊断与优化**

Strands Evals 是一个 Python 评测框架，覆盖输出评估、轨迹分析、工具使用评估与多轮交互评估；内置 LLM-as-a-Judge 与多模态 MLLM 评审器、基于 OpenTelemetry 轨迹的评估、自动实验生成、失败检测与根因分析、混沌故障注入以及红队安全测试。安装后附带 strands-evals 命令行（8 个子命令）用于 CI 场景，并带本地 UI 浏览实验、报告、会话与优化运行，支持以 Markdown/JSON 形式供编码 Agent 读取。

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

- 多种评测类型：输出、轨迹、工具使用、交互评估
- LLM-as-a-Judge 与多模态 MLLM-as-a-Judge 评审器
- 失败检测、根因分析与修复建议
- 红队对抗测试（Crescendo、GOAT、PAIR 等）与混沌故障注入

## 适用场景

- 在 CI 中对 Agent 实验做 schema 校验与回归评测
- 分析 Agent 会话失败原因并定位根因
- 对 Agent 做红队安全测试
- 在本地 UI 中浏览、比较评测报告并复制失败行为提示词

## 场景标签

 · 领域:LLM 基础设施/评测监控

## 证据(README 行号)

> L9:  A comprehensive evaluation framework for AI agents and LLM applications.
> L31: Strands Evaluation is a powerful framework for evaluating AI agents and LLM applications. From simple output valida
> L41: - **Trace-based Evaluation**: Analyze agent behavior through OpenTelemetry execution traces

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/evals 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 242 --> 275
    line [250, 244, 252, 255, 258, 260, 261, 262, 263, 268, 270, 273]
```

2026-11-02 250 → 2026-12-05 273（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `7ed56b4a7c5e` · [字段定义](../../DATASET.md)*
