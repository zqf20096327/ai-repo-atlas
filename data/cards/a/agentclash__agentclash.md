# agentclash/agentclash

⭐ 40 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/agentclash/agentclash) · [官网](https://www.agentclash.dev) · 组织维护

**给 AI agent 做同任务对比评测与 CI 回归门禁的平台**

AgentClash 提供 CLI 与托管/自托管 API，将相同任务在多个模型与 agent harness 间做对头式评测：任务、输入、沙箱、校验器与评分以 YAML challenge pack 定义，内置 12 个示例 pack；结果以 scorecard 呈现模型与工具调用、产物、分数与失败证据。支持多轮对话与提示注入、沙箱边界等安全评测，可将失败转成可复现的回归数据集；CI 场景下对比候选运行与基线，回归时令 CI 失败，并提供 GitHub Action。MIT 许可，默认指向托管 API，也可自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一任务对头式评测：模型与 agent harness 共享工具与约束
- YAML challenge pack 定义任务、沙箱、校验器与评分，内置 12 个示例 pack
- CI release gate 对比基线，回归时使 CI 失败，附 GitHub Action
- 提供面向 claude/codex/cursor 等 CLI 主机的 Agent Skills 集成

## 适用场景

- 发布前用 CI 门禁对比候选运行与基线，拦截 agent 能力回归
- 将评测失败沉淀为数据集与可重复执行的回归套件
- 测试多轮对话与提示注入等安全场景
- 为编码 agent 安装技能包以调用 CLI 读报告、写 pack

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: AgentClash is an open-source AI agent evaluation and benchmarking platform that runs the same task head-to-head acro
> L56: - **CI release gates:** Compare candidate runs with baselines and catch regressions before release. See CI/CD agent
> L122: Supported CLI integration hosts are `claude`, `codex`, `cursor`, `openclaw`, `hermes`, and `opencode`. GitHub CLI 

## 星数曲线

```mermaid
xychart-beta
    title "agentclash/agentclash 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-20"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-12-04 39 → 2026-12-20 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `215195e9ff38` · [字段定义](../../DATASET.md)*
