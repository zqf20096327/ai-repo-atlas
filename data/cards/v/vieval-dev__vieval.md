# vieval-dev/vieval

⭐ 74 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/vieval-dev/vieval) · [官网](https://vieval.dev/en/) · 组织维护

**基于 Vitest 的 agent/模型评测框架**

以 Vitest 风格 API（describeTask、caseOf、expect）编写评测任务的框架，评测文件与产品代码同仓维护。提供项目/评测/任务三层矩阵调度、多 workspace 并排 comparison 运行、实时终端输出、JSON 报告工件与排行榜。支持内置聊天模型注册与自定义执行器（ASR/TTS/图像等非聊天负载），通过 attempt/retry 机制估计可靠性。需要 Node.js 22.12+，通过 npm 分发并提供 CLI 与可选 viewer。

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

- Vitest 风格评测编写 API（describeTask/caseOf/expect）与 *.eval.* 文件自动发现
- run/eval 矩阵与三层配置继承，支持多 workspace 并排对比与排行榜输出
- 同一 CLI 产出人类可读终端输出与机器可读 JSON/报告工件
- 自定义 executor 支持非聊天领域负载

## 适用场景

- 为 agent 或模型流水线编写可重复运行的评测任务集
- 并行对比多个 agent 实现并生成排行榜
- 用矩阵参数批量评测不同模型/数据集/rubric 组合

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Vitest-style evaluation framework for agents, models, and task pipelines.
> L11: `vieval` keeps eval authoring close to product code while giving you repeatable task discovery, matrix scheduling, 

## 星数曲线

```mermaid
xychart-beta
    title "vieval-dev/vieval 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 72 --> 75
    line [73, 74, 74]
```

2026-12-04 73 → 2027-01-02 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8852660737d6` · [字段定义](../../DATASET.md)*
