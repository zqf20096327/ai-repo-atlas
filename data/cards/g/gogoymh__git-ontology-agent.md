# gogoymh/git-ontology-agent

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护

**以 git 分支管理 agent 任务中途请求与合并的框架**

一个 Python 实现的 agent 运行机制：把用户的每条新请求作为 git 分支（req/<n>），由决策模型判定其与进行中任务的关系（补充/更正/独立/取消/进度），本体以类型化 claim 记录工作状态并维护依赖图，从而只重做受影响的步骤；合并时按 claim 类型规则解决冲突，并依据 claim status 生成中途答案与最终答案。使用 git plumbing 提交、无 checkout。Python 3.9+，零第三方依赖，通过 MCP 与终端 UI 使用。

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

- 每条请求一个 git 分支，claim 级三方合并替代行级冲突
- 本体依赖图决定只重做受影响的 claim，不整体重来
- 决策模型输出 k1-k5 中性键判定请求关系，置信度低于阈值时向用户追问
- 中途/最终答案按 claim status 措辞，不把未定工作当作事实陈述

## 适用场景

- 任务执行中追加约束或更正，希望只重做受影响的步骤
- 任务进行中插入独立问题并即时得到回答
- 需要追溯每个结果来自哪条请求的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L145: |#|Step|Engine|What happens|
> L151: |5|Merge|git + decision model|claim-level merge into `main`; type rules first (②), anything left is asked in the f

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-05", "2026-12-08"]
    y-axis "stars" 0 --> 39
    line [3, 23, 31, 34, 35, 36, 36]
```

2026-11-22 3 → 2026-12-08 36（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `64a92bf9c386` · [字段定义](../../DATASET.md)*
