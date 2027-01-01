# AlchemyInCode/plumloom-autoeval-oss

⭐ 33 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/AlchemyInCode/plumloom-autoeval-oss) · 组织维护

**评估 LLM 与 agent 行为的 CLI/MCP 工具，用于 CI 发布门禁**

开源 CLI 与 MCP 服务器，通过 Plumloom 托管 EvalEngine 评估 LLM 与 agent 行为：支持场景评估（多 trial、rubric 打分）、对话评级与 agent 执行路径评级。可靠性机制包括 judge 隔离、judge 校准、多 judge 打分与 95% 置信区间统计；提供 CI 发布门禁（PASS/FAIL/INCONCLUSIVE 退出码）与基于变更路径的 preExecution 策略。集成 Codex、Claude Code 等编码 agent，支持团队共享工作区。需 Node.js 22.13+，评估由托管引擎执行。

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

- 场景/对话/agent trace 三类评估方法，支持多 trial 与置信区间
- judge 隔离、judge 校准与多 judge 打分降低评分波动
- CI 门禁输出 PASS/FAIL/INCONCLUSIVE 退出码，支持 GitHub Actions 报告
- MCP 服务器与 Claude Code 插件接入编码 agent 工作流

## 适用场景

- 在 CI 中用评估分数门禁 LLM/agent 应用发布
- 量化单次 trial 的评分波动，验证可靠性
- 让编码 agent 在工作流中直接调用评估工具
- 团队共享评估方法与结果协作做发布决策

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: Autoeval is an open-source CLI and MCP server for evaluating LLM and agent behavior. Powered by Plumloom's hosted E
> L88: The CLI and local MCP server submit evaluations to Plumloom's hosted EvalEngine, which runs and scores them. The CL

## 星数曲线

```mermaid
xychart-beta
    title "AlchemyInCode/plumloom-autoeval-oss 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-28 33 → 2027-01-01 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `378c3917192e` · [字段定义](../../DATASET.md)*
