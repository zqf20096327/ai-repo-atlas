# tale-project/tale

⭐ 55 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tale-project/tale) · [官网](https://tale.dev) · 组织维护

**给团队与 AI agent 提供共享任务工作区的自托管协作平台**

Tale 提供一个团队与 AI agent 共用的项目工作区：任务看板、任务分配（人或 agent）、进度跟踪与结果审阅，附带讨论、项目知识与交付文件的管理。每个 agent 可配置运行时、模型、技能与工具，运行在持久沙箱中，支持 manager agent 委派任务；另含自动化工作流、Arena 双模型对比、连接器与治理策略。支持自托管（Docker/Compose）或托管云，代码 MIT 许可，专业运维与支持另行提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 agent 配置运行时（Claude Code、Codex、Gemini CLI 等 9 种）与凭据
- agent 运行于持久沙箱，容量限制可配置，manager agent 可委派任务
- 版本化自动化工作流：定时启动、流程步骤、连接器审批
- 本地实例通过发布 CLI 脚本一键安装，数据用 Docker 卷持久化

## 适用场景

- 把公司问题建成任务，分派给团队或 agent 协同完成
- 用 manager agent 自动委派与协调后续工作
- 在 Arena 中并排对比两个模型的回答并投票
- 自托管搭建带治理策略与审计的团队 AI 工作平台

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: Tale gives teammates and AI agents a shared project workspace. Add tasks to the board, assign people or agents, fol
> L15: Choose each agent’s runtime, model, skills, and tools. Equip a manager agent to delegate ready tasks and coordinate
> L58: **Which agent runtimes can I use?** Tale includes Claude Code, Codex, Cursor, Gemini CLI, Hermes, OpenClaw, OpenCod

## 星数曲线

```mermaid
xychart-beta
    title "tale-project/tale 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-22", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 49 --> 56
    line [50, 52, 53, 54, 55, 55]
```

2026-12-04 50 → 2027-01-02 55（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `97250eccd82a` · [字段定义](../../DATASET.md)*
