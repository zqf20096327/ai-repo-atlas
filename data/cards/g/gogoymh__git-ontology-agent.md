# gogoymh/git-ontology-agent

⭐ 39 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护

**把每次请求做成 git 分支、用本体决定重做与合并的 agent 运行框架**

面向 agent 开发者的框架：将用户请求映射为 git 分支（req/<n>），工作状态以类型化 claim 记录，配合本体追踪依赖图，判断新消息与进行中任务的关系（补充/更正/独立/取消/进度），只重做受影响的步骤；合并按 claim 类型规则解决冲突，并以状态决定中间回答措辞。用 git plumbing 操作提交，无需 checkout。Python 3.9+ 实现，声明零依赖，通过 MCP 与终端 UI 提供接口，需外接 LLM 与决策模型。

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

- 每请求一个 git 分支，claim 级三向合并与类型化冲突规则
- 依赖图驱动：变更只重做受影响的 claim，不从头开始
- 中间/最终回答分离，按 claim status 决定表述
- 声明零依赖，支持 MCP 接入与终端 UI

## 适用场景

- 任务进行中追加约束，只重算受影响步骤而不推倒重来
- 并行处理独立请求并各自合并返回结果
- 需要追溯最终答案中每个结论来自哪条请求

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L145: |#|Step|Engine|What happens|
> L167: // what the agent sends the decision model (Typesafe Jev)

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 42
    line [3, 23, 31, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-22 3 → 2026-12-18 39（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `284073a08347` · [字段定义](../../DATASET.md)*
