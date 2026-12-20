# liuyanghejerry/Clausura

⭐ 205 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/liuyanghejerry/Clausura) · 个人维护 · 中文 README

**给 CI/CD 流水线做确定性门禁的 agent CLI 工具**

面向 CI/CD 流水线的 agent CLI：在代码库上运行有边界的 LLM agent 任务，抽取结构化 findings，再由确定性规则引擎评估并输出 0/1/2/3 退出码与 SARIF v2.1.0 报告。支持迭代数、超时、token 与美元成本预算等运行上限，未完成运行默认 fail-closed。可复用社区 Markdown skill 文件作评审提示词（渐进式披露加载），findings 可经 System One 决策模型或 LLM-as-a-Judge 二次核验。以 Rust 单静态二进制分发，无运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性门禁：规则引擎决定 pass/fail，退出码 + SARIF v2.1.0 输出
- 运行边界控制：max_iterations/timeout/token_budget/max_cost_usd，fail-closed 默认
- 兼容 OpenAI-compatible、Anthropic 与自定义企业端点三类 LLM 供应商
- 支持社区 Markdown skill 复用与 findings 二次核验（决策模型或 LLM-as-a-Judge）

## 适用场景

- 在 PR 合并前用 LLM 做代码评审并通过阈值控制流水线是否通过
- 跨多个仓库强制执行团队编码约定
- 扫描源码校验 i18n 词条覆盖情况
- 按项目约定检查代码架构合规性

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Clausura is a platform-agnostic agent CLI tool built for CI/CD pipelines. It runs bounded LLM agent tasks against y
> L13: **Key philosophy: closed-loop execution with deterministic gating.** The LLM finds issues. The rule engine decides 
> L82: ## Supported LLM Providers

## 星数曲线

```mermaid
xychart-beta
    title "liuyanghejerry/Clausura 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 204 --> 206
    line [205, 205]
```

2026-11-21 205 → 2026-12-20 205（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9d6602e0ccd8` · [字段定义](../../DATASET.md)*
