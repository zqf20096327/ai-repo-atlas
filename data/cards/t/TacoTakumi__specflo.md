# TacoTakumi/specflo

⭐ 18 · Python · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/TacoTakumi/specflo) · [官网](https://tacotakumi.github.io/specflo/) · 个人维护

**给 AI 编码 agent 加规格驱动流程的 Python CLI**

specflo 是一个 Python CLI，附带 skills 与 hooks，为 AI 编码 agent 提供 brainstorm→spec→plan→execute 的四阶段流程，每个阶段的产物（规格、计划、决策、任务）以纯 markdown 写入磁盘而非依赖模型上下文。支持多项目跟踪与检查点恢复，内建评审轮次机制（blocker/should-fix/nit 分级、delta 轮、harden 轮）。提供 quick/fast/full/harden/research 五种级别。Claude Code 与 pi 开箱集成，opencode 与 Hermes 获得技能，其他 harness 可直接驱动 CLI。需要 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四阶段门控流程：artifact 校验通过才能进入下一阶段
- 状态存于磁盘 markdown 文件与检查点，可随时清除上下文后恢复
- 结构化评审机制：finding 分级、回归标记、轮次预算与豁免
- 内建评审轮次机制（blocker/should-fix/nit 分级、delta 轮、harden 轮）五种级别：quick 一文档单检查，full 全流程逐阶段审批

## 适用场景

- 让本地较小的模型也能参与有纪律的多阶段开发流程
- 在 monorepo 中并行管理多个 agent 开发项目并随时暂停恢复
- 为 agent 产出的代码建立带评审门控的合并标准

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Spec-driven software engineering for coding agents.** specflo is a Python CLI
> L23: - **Pluggable into any harness that can run a CLI and read markdown.** Claude

## 星数曲线

```mermaid
xychart-beta
    title "TacoTakumi/specflo 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-18", "2027-01-01"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-02 16 → 2027-01-01 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `becaffb40fb7` · [字段定义](../../DATASET.md)*
