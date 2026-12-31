# strands-agents/evals

⭐ 296 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/strands-agents/evals) · [官网](https://strandsagents.com) · 组织维护

**AI agent 与 LLM 应用的评估框架 SDK**

面向 AI agent 与 LLM 应用的评估 SDK，以 Python 包发布并附带 CLI。提供输出评估、轨迹分析、工具使用评估、MLLM-as-a-Judge 多模态评估、LLM-as-a-Judge、基于 OpenTelemetry 轨迹的分析、自动实验生成、失败检测与根因诊断、混沌故障注入、红队对抗测试与 agent 配置优化搜索等能力。安装后提供 strands-evals 命令行（8 个子命令）及本地 UI，可浏览报告、编辑用例并输出 Markdown 供编码 agent 读取，适合 CI 集成。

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

- 输出/轨迹/工具使用/多轮交互等多类评估，内置 LLM-as-a-Judge 与 MLLM-as-a-Judge
- 失败检测与根因分析，给出修复建议；支持混沌测试与红队攻击策略
- strands-evals CLI 覆盖运行、校验、报告、诊断、生成、优化等 8 个子命令
- 本地 UI 支持 token 鉴权、报告对比及 Copy as Markdown 供 agent 读取

## 适用场景

- 为 agent 应用建立自动化评估并在 CI 中做门禁校验
- 诊断 agent 会话失败原因并定位根因
- 对 agent 做红队安全测试与韧性混沌测试
- 搜索更优的 agent 提示词/工具/技能配置

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9:  A comprehensive evaluation framework for AI agents and LLM applications.
> L31: Strands Evaluation is a powerful framework for evaluating AI agents and LLM applications. From simple output valida
> L35: - **Multiple Evaluation Types**: Output evaluation, trajectory analysis, tool usage assessment, and interaction eva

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `36fd5dd4b9c1` · [字段定义](../../DATASET.md)*
