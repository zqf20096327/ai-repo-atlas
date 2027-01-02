# agentclash/agentclash

⭐ 44 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/agentclash/agentclash) · [官网](https://www.agentclash.dev) · 组织维护

**AI agent 评测与基准平台：同一任务跨模型/agent 对打并作 CI 门禁**

开源的 AI agent 评测与基准平台，将同一任务以头对头方式在多个模型与 agent harness 上运行，共享工具与约束。任务以 YAML 形式的 challenge pack 定义（输入、沙箱、校验器、评分），提供回放与记分卡查看工具调用、产物与失败证据；可对比候选运行与基线并在 CI 中因回归而失败。提供 npm 分发的 Go CLI 与 GitHub Action，平台可使用托管 API 或自托管，MIT 许可，仓库为含 Go 后端与 Next.js 前端的 monorepo。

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

- 头对头评测：同一任务下共享工具与约束运行模型与 agent harness
- YAML challenge pack 定义任务、沙箱、校验器与评分，内置 12 个示例 pack
- CI release gate 对比基线与候选运行，回归时使 CI 失败
- 多轮与安全评测：对话测试、prompt injection、沙箱边界

## 适用场景

- 发布前用 CI 门禁拦截 agent 回归
- 将失败案例整理为可复现的回归测试集
- 对 agent 做多轮对话与 prompt injection 安全评测
- 在浏览器中试跑 agent 并查看记分卡

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: AgentClash is an open-source AI agent evaluation and benchmarking platform that runs the same task head-to-head acro
> L56: - **CI release gates:** Compare candidate runs with baselines and catch regressions before release. See CI/CD agent

## 星数曲线

```mermaid
xychart-beta
    title "agentclash/agentclash 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-28", "2027-01-02"]
    y-axis "stars" 38 --> 44
    line [39, 40, 43, 43]
```

2026-12-04 39 → 2027-01-02 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1341a5f928da` · [字段定义](../../DATASET.md)*
