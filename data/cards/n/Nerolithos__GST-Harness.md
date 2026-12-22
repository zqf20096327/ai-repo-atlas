# Nerolithos/GST-Harness

⭐ 12 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Nerolithos/GST-Harness) · 个人维护 · 中文 README

**给带评分任务的 agent 迭代提供评审、回归门与可审计记忆的 Python 框架**

GST（Genius·Student·Teacher）是一个 Python agent harness：用户提供基线与可复现 judge，Student 提出补丁、Teacher 可选评审、Genius 评估打分；接受变更前按分桶检查均值与每个桶的回归，默认对受保护桶有否决权。机制包括带候选哈希与分桶差值的证据型记忆、off/self/independent/adaptive 四档评审、SQLite 存储每轮制品与分数以支持断点续跑、自定义 grader（argv 命令）与 holdout 验证门。提供离线示例任务（无需 API key）与测试套件。README 明示生成的可执行代码需在 evaluator 中做隔离，evaluator 命令本身以宿主机权限运行。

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

- 分桶回归门：均值改善但单桶变差的候选默认被否决
- 证据型记忆：检索笔记携带候选哈希与实测分桶差值
- SQLite 记录每轮制品/分数/用量，可按 run ID 续跑
- off/self/independent/adaptive 四档评审成本控制

## 适用场景

- 为求解器或优化排行榜任务搭建带评分的 agent 迭代循环
- 对模型/配置/规则集调优时拦截被均值掩盖的分桶回归
- 需要每轮变更可审计、可复现的实验流程

## 场景标签

`模型评测` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An agent harness for problems with a judge and a score.**
> L7: Give GST a baseline and a grader. The **Student** proposes a patch, the **Teacher** reviews when configured, and the
> L13: Use GST when you can supply a baseline, a repeatable judge, and a clear direction of improvement. The candidate can

## 星数曲线

```mermaid
xychart-beta
    title "Nerolithos/GST-Harness 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-14", "2026-12-17", "2026-12-22"]
    y-axis "stars" 8 --> 13
    line [9, 10, 12, 12]
```

2026-12-07 9 → 2026-12-22 12（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3e8718eb937e` · [字段定义](../../DATASET.md)*
