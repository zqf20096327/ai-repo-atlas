# liuyanghejerry/Clausura

⭐ 205 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/liuyanghejerry/Clausura) · 个人维护

**在 CI 流水线中以确定性规则把关 LLM agent 审查结果的 CLI**

面向 CI/CD 流水线的 agent CLI：对代码库运行有界的 LLM agent 任务，提取结构化 findings，再由确定性规则引擎评估并输出 0/1/2/3 退出码与 SARIF v2.1.0 报告。提供迭代次数、超时、token 预算等运行上限，缺省 fail-closed；支持复用社区 skill 文件作为审查提示，并可选 LLM-as-a-Judge 或决策模型对 findings 二次核验。单一静态二进制，无运行时依赖，支持 OpenAI 兼容、Anthropic 兼容及自定义三类供应商接入。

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

- LLM 产出 findings、规则引擎判定、流水线获得二进制结果的三段式闭环
- max_iterations/timeout_secs/token_budget 等运行边界，缺省 fail-closed
- 兼容 OpenAI 与 Anthropic 两类 API 及企业自定义端点
- 可复用社区 SKILL.md，采用渐进式披露节省 token 预算

## 适用场景

- 在 PR 合并前对代码审查违规设置流水线门禁
- 跨仓库强制执行编码规范的一致性检查
- 按 findings 阈值决定流水线是否失败
- 扫描源码验证 i18n 词条覆盖与架构约束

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
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 204 --> 206
    line [205, 205]
```

2026-11-18 205 → 2026-12-17 205（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5160ce555ebb` · [字段定义](../../DATASET.md)*
