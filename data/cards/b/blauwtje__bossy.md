# blauwtje/bossy

⭐ 15 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/blauwtje/bossy) · [官网](https://blauwtje.github.io/bossy/) · 个人维护

**Claude Code 多模型编排插件：按任务难度路由模型降低成本**

以 Claude Code 插件形式安装的编排层：用户通过 /bossy:orchestrate 提交请求后，orchestrator 将工作拆分，小任务由会话当前模型（如 Sonnet）完成，困难部分按判定下限路由到更高档模型；另有 researcher/builder/checker/reviewer 等 agent 分工。提供 lite/full/off 三种模式、跨会话计划文件（/bossy:spec、/bossy:build）、状态栏与按模型的支出报告。仅限 Claude Code 运行，需要 git 与 node 22+。README 附带其自测基准数据并声明局限与区间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /bossy:orchestrate 单命令编排，orchestrator 自动拆分任务并选择模型
- 五个角色 agent（orchestrator/researcher/builder/checker/reviewer）分工
- 跨会话保留计划与已确认决策的 spec/build 流程
- 状态栏显示会话成本与单轮成本，/bossy:gain 按模型输出支出

## 适用场景

- 在 Claude Code 中用较低档模型完成日常编码任务、困难部分再上调
- 跨多个会话推进大型重构并保留已确认决策
- 按模型查看编码会话的成本支出

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: **One command is all you need:** `/bossy:orchestrate <request>`
> L46: Claude Code only. Needs `git` and `node` 22+.
> L89: |`/bossy:orchestrate`|**The only one you need.** Leads one request on your session's model and gives each worker th

## 星数曲线

```mermaid
xychart-beta
    title "blauwtje/bossy 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-16 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e395974fc1ee` · [字段定义](../../DATASET.md)*
