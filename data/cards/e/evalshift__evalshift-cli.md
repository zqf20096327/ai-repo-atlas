# evalshift/evalshift-cli

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/evalshift/evalshift-cli) · [官网](https://www.evalshift.dev) · 组织维护

**LLM 迁移与回归测试 CLI：比较模型输出、工具调用并在 CI 中门禁**

面向开发者的 Python CLI：将 AI agent 的提示与请求在当前模型与候选模型上回放，比较回答、工具调用、成本与延迟，生成自包含 HTML 报告；支持从录制流量构建用例套件（capture SDK 记录请求与工具调用），通过 LiteLLM 调用各家模型，配 migration_policy 后可在 CI 中以 --policy-gate 按判定退出码门禁。本地比较无需账号，但比较调用为计费 API；托管版提供共享历史与 PR 报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回放真实 agent 流量并比较两个模型的回答、工具调用、成本与延迟
- 工具调用评估覆盖工具选择、参数、顺序与并行调用
- 统计学方法：配对检验、效应量、95% 置信区间、Benjamini-Hochberg 校正
- CLI 免费且无遥测，报告可离线查看，report.json 供自动化使用

## 适用场景

- 迁移到新模型前检测输出格式、语义与工具调用的回归
- 在 CI 中门禁模型变更，fail 时使构建失败
- 从生产录制流量构建可回放的测试套件

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **EvalShift is an open-source Python CLI for LLM migration and regression testing.**
> L157: EvalShift calls models through LiteLLM. `evalshift init --provider` has

## 星数曲线

```mermaid
xychart-beta
    title "evalshift/evalshift-cli 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-10", "2026-12-13", "2026-12-22"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 18, 19, 19]
```

2026-11-23 14 → 2026-12-22 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3b3005ae9426` · [字段定义](../../DATASET.md)*
