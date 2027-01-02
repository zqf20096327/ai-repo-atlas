# gogoymh/git-ontology-agent

⭐ 43 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gogoymh/git-ontology-agent) · [官网](https://goyodrive.com/) · 个人维护

**用 git 分支与本体内存管理 agent 任务中途插入请求的框架**

一个 Python（3.9+，零依赖）实现的 agent 任务编排层：每条用户请求开一个 `req/<n>` git 分支，工作状态以带类型与依赖关系的 claims 记录；由决策模型判定新消息与进行中任务的关系（supplement/correction/independent/cancel/progress），只重做受影响的 claim，并按类型规则做 claim 级三方合并。支持中途答案（interim）与合并后最终答案，可溯源到产生它的请求，还可将文件编辑作为单次 commit 应用。通过 MCP 接入，需连接模型后使用。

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

- 每请求一个 git 分支，claim 级依赖图决定只重做受影响步骤
- 决策模型判定 5 类关系（supplement/correction/independent/cancel/progress），置信度低于阈值时改为向用户提问
- 按 claim 类型规则解决合并冲突，剩余冲突交由用户回复裁决
- interim/final 两级答案，按 claim status 选择措辞并标注来源请求

## 适用场景

- 任务执行中追加约束或纠正，只重做受影响部分而非全部重来
- 在 agent 工作期间插入无关问题并立即得到回答
- 追踪最终答案中每个结果来自哪条请求

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Why use Git and an ontology for an agent?**
> L21: Git lets the agent keep working on one branch while it handles a separate request on another. The ontology tracks d
> L144: |#|Step|Engine|What happens|

## 星数曲线

```mermaid
xychart-beta
    title "gogoymh/git-ontology-agent 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 44
    line [35, 36, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-12-04 35 → 2027-01-02 43（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d81dcf8ccc11` · [字段定义](../../DATASET.md)*
