# liuyanghejerry/Clausura

⭐ 205 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/liuyanghejerry/Clausura) · 个人维护 · 中文 README

**面向 CI/CD 流水线的确定性 LLM agent 门禁 CLI**

Clausura 是为 CI/CD 流水线构建的 agent CLI 工具：在代码库上执行有界的 LLM agent 任务，抽取结构化 findings，按确定性门禁规则评估并输出 pass/fail 退出码，全程无人在环。运行受 max_iterations、token/token 成本预算等边界约束，不完整运行默认 fail-closed；输出 0/1/2/3 退出码与 SARIF v2.1.0，并保留 append-only 运行事件日志与 findings 台账。提供 skills 复用、MCP 工具、findings 验证（System One 模型或 LLM-as-a-Judge）与 USD 成本预算机制。以单一静态二进制发布，无运行时依赖。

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

- 确定性门禁：LLM 找问题，规则引擎判定是否阻断流水线，退出码 0/1/2/3 + SARIF v2.1.0
- 运行边界控制：max_iterations、timeout_secs、token_budget、max_cost_usd，不完整运行默认 fail-closed
- findings 验证：System One 决策模型或 LLM-as-a-Judge，验证 fail-open 不会阻断 CI
- skills 渐进披露加载与社区 SKILL.md 复用；单一静态二进制无运行时依赖

## 适用场景

- 在 PR 合并前用 LLM 代码审查结果做流水线门禁
- 跨仓库一致性检查与架构规范校验
- 按阈值智能判定：仅当 findings 超限才 fail 流水线
- 扫描源码验证 i18n 词条覆盖

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Clausura is a platform-agnostic agent CLI tool built for CI/CD pipelines. It runs bounded LLM agent tasks against y
> L13: **Key philosophy: closed-loop execution with deterministic gating.** The LLM finds issues. The rule engine decides 

## 星数曲线

```mermaid
xychart-beta
    title "liuyanghejerry/Clausura 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 204 --> 206
    line [205, 205]
```

2026-11-28 205 → 2026-12-27 205（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b1d670227e20` · [字段定义](../../DATASET.md)*
