# liuyanghejerry/Clausura

⭐ 205 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/liuyanghejerry/Clausura) · 个人维护 · 中文 README

**CI/CD 流水线中的 LLM agent 门禁 CLI：结构化产出 pass/fail**

面向 CI/CD 流水线的 CLI 工具：运行有界 LLM agent 任务扫描代码库，抽取结构化 findings，用确定性门禁规则（严重度、数量阈值、路径匹配）评估后以退出码 0/1/2/3 与 SARIF v2.1.0 报告给出 pass/fail。支持 max_iterations、timeout、token 与 USD 预算等运行上限，fail-closed 处理未完成运行，提供 skills 复用、findings 二次校验（决策模型或 LLM-as-a-Judge）与 append-only 审计日志。以静态单二进制分发，也可 Docker 运行。面向需要在合并前做代码审查门禁、跨仓一致性检查的开发团队。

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

- 确定性门禁规则引擎输出退出码 0/1/2/3 + SARIF v2.1.0
- 运行上限：max_iterations/timeout/token_budget/max_cost_usd，fail-closed 默认
- 支持 OpenAI 兼容、Anthropic 原生 API 与自定义企业内网 endpoint
- findings 校验：System One 决策模型或 LLM-as-a-Judge，fail-open 不阻塞 CI

## 适用场景

- 在 PR 合并前用 LLM 扫描违规并通过门禁规则决定是否阻断流水线
- 在 CI 中强制多个仓库之间的代码规范一致性
- 扫描 i18n 覆盖并校验 locale 完整性
- 用 token/成本预算控制 agent 在 CI 中的资源消耗

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Clausura is a platform-agnostic agent CLI tool built for CI/CD pipelines. It runs bounded LLM agent tasks against y
> L13: **Key philosophy: closed-loop execution with deterministic gating.** The LLM finds issues. The rule engine decides 
> L31: If you are building an interactive coding agent, use a generic harness. If you need a *deterministic gate in CI* — 

## 星数曲线

```mermaid
xychart-beta
    title "liuyanghejerry/Clausura 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 204 --> 206
    line [205, 205]
```

2026-12-01 205 → 2026-12-31 205（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c6b94e6602a0` · [字段定义](../../DATASET.md)*
