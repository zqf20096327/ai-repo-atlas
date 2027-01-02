# MichaelShii/dsh-plugin-teamflow

⭐ 27 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/MichaelShii/dsh-plugin-teamflow) · 个人维护 · 中文 README

**研发团队多 Agent 流水线插件：一句话需求走到验收交付**

DeepSeek Harness（dsh）宿主的分发插件，把用户一句话需求编排为需求→PRD→设计→并行开发→QA→验收的多 Agent 流水线，默认 3 路并发（上限 8）。机制上要求各阶段给出「命令+退出码+断言数」验证证据防假交付，QA 缺陷自动打回复验（≤2 轮），进程中断后从首个未完成阶段断点续跑。提供 Web 工作台（流水线图、拖拽 Backlog 看板、token 成本明细）与 12 个 teamflow_* 工具。限制：必须运行于 dsh 宿主 web/desktop profile，不能独立运行，宿主版本有严格区间要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 团队按蓝图拆分可并行任务（默认 3 路并发，上限 8）
- 防假交付：阶段须提供命令+退出码+断言数的验证证据，验收只认显式结论行
- 断点续跑：崩溃/重启后从第一个未完成阶段继续，已完成阶段复用产物
- Web 工作台双入口：会话内 tab 与跨会话全局面板，含拖拽看板与 token 计量

## 适用场景

- 从一句话需求自动走完 PRD、开发、QA 到验收的完整交付流程
- 流水线中断后从断点重跑，复用已完成阶段产物
- 通过看板跟踪产品线 backlog、缺陷打回与人工介入

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: TeamFlow 团队研发流水线 —— DeepSeek Harness 可分发插件（`dsh plugin --profile web add` 安装）。
> L46: - **一句话需求 → 可验收的交付**：从需求到 PRD / 技术方案 / 并行开发 / QA / 验收全链路自动编排，每个阶段有任务卡、有产物、有结论；机械小改动可用 `patch` / `lite` 档裁剪阶段集，不必为一行
> L163: > 注意：`@deepseek-ai/*` 为宿主私有包，运行需 DeepSeek Harness（dsh）宿主环境；本包不发布也无法独立运行。

## 星数曲线

```mermaid
xychart-beta
    title "MichaelShii/dsh-plugin-teamflow 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 24, 25, 26, 24, 25, 26, 26]
```

2026-12-04 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `99f3585a20a5` · [字段定义](../../DATASET.md)*
