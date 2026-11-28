# strands-agents/evals

⭐ 263 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/strands-agents/evals) · [官网](https://strandsagents.com) · 组织维护

**为开发者提供 AI agent 与 LLM 应用的评测框架**

Strands Evals SDK 是面向 AI agent 与 LLM 应用评测的 Python 框架与 CLI：支持输出评测、轨迹分析、工具使用评估、多轮对话模拟、LLM-as-a-Judge 打分、基于 OpenTelemetry 轨迹的评估、失败检测与根因分析、混沌注入、agent 配置优化与红队安全测试。实验以 JSON 序列化管理，CLI 提供运行、校验、报告、诊断、优化等 8 个子命令，并带本地 UI 浏览实验与报告、可导出 Markdown 给编码 agent 使用。安装经 pip，optimization 为可选 extra。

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

- 多种评测类型：输出、轨迹、工具使用、多轮交互、多模态 LLM-as-a-Judge
- 失败检测与根因分析，附修复建议
- 通过 Strands 插件钩子做确定性故障注入的混沌测试
- 内置 CLI（8 个子命令）与本地 UI，支持 Copy as Markdown 供编码 agent 读取

## 适用场景

- 上线前对 agent 的轨迹与工具调用做自动化评测
- 在 CI 中以 CLI 校验并运行实验文件
- 对 agent 会话做失败检测与根因诊断
- 以红队攻击策略做对抗性安全测试

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L9:  A comprehensive evaluation framework for AI agents and LLM applications.
> L31: Strands Evaluation is a powerful framework for evaluating AI agents and LLM applications. From simple output valida
> L43: - **Custom Evaluators**: Extensible framework for domain-specific evaluation logic

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/evals 星数(近 15 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28"]
    y-axis "stars" 243 --> 264
    line [244, 246, 247, 248, 249, 250, 244, 252, 255, 258, 260, 261, 262, 263, 263]
```

2026-10-26 244 → 2026-11-28 263（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `f47ec189ca92` · [字段定义](../../DATASET.md)*
