# gogoymh/git-ontology-agent

⭐ 41 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护 · 中文 README

**用 git 分支与本体裁决管理 agent 任务中途插话的开发库**

一个 Python 3.9+ 零依赖库：把 agent 收到的每条新请求开成一个 `req/<n>` git 分支，由决策模型判定与进行中请求的关系（补充/更正/独立/取消/进度），本体以类型化 claim 记录工作状态与依赖图，只重做受影响的步骤；合并时按 claim 类型规则做三方合并，阈值存于 policy.yaml。提供中途/最终回答、结果溯源、终端 UI 与 MCP 接入，提交只用 git plumbing 完成。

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

- 每请求一分支，claim 级依赖图决定只重做受影响步骤
- 决策模型判定五种请求关系，置信度低于阈值时回退询问
- 按 claim 类型规则合并（Constraint 叠加、Assumption 取更正等）
- 中途回答按 claim 状态措辞，final 回答附请求来源溯源

## 适用场景

- 构建支持任务中途追加约束/更正的对话式 agent
- 多个请求并行时保持各自结果互不污染并按来源合并
- 为 agent 工作状态建立可审计的 claim 与提交历史

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L144: |#|Step|Engine|What happens|
> L166: // what the agent sends the decision model (Typesafe Jev)

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 33 --> 42
    line [34, 35, 36, 37, 38, 39, 40, 41, 41]
```

2026-11-27 34 → 2026-12-26 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fb9a29d222f9` · [字段定义](../../DATASET.md)*
