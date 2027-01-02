# jzjzzzzzzz/agent-me

⭐ 616 · HTML · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jzjzzzzzzz/agent-me) · [官网](https://jz-ai-chat.com) · 个人维护

**从个人经历与决策中学习记忆的本地 AI 分身**

Agent-Me 是一个可本地运行的个人 AI 分身工具：用户接入笔记、经历与决策记录，系统以版本化 SQLite 存储分层记忆（经历、核心记忆、检索、时间、决策、反馈六层），检索用本地词汇与子词混合信号而非外部向量服务。用户可审查每条候选记忆，选择保留、更正或遗忘；决策层在稳定分组对选择预测有改进时才提出问题。默认无需 API key；外部推理为可选路径，通过 OpenAI 兼容接口接入。前后端为 Python/FastAPI 与 React/TypeScript，个人模式默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六层记忆结构：经历、核心记忆、混合检索、时间、决策、反馈
- 所有记忆可审查、更正、撤销来源或删除，本地 SQLite 存储无独立图/向量服务
- 决策层按条件提问并用习惯基线回放检验问题是否有效
- 提供 HTTP API、CLI 供其他本地 agent 调用

## 适用场景

- 把个人笔记与决策历史导入私有工作区，让分身回答关于自己的问题
- 记录设计评审等重复性决策，让分身在新条件下给出估算
- 通过本地 API 把个人记忆接入自己开发的其他 agent

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### A personal AI twin that learns from your decisions.
> L5: Connect your notes, experiences and choices. See what your twin remembers, why it asks a question, and how its view 
> L82: |Decisions|Compares like-for-like choices. It asks about a condition only when stable groups predict different choi

## 星数曲线

```mermaid
xychart-beta
    title "jzjzzzzzzz/agent-me 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 587 --> 640
    line [633, 634, 635, 636, 598, 597, 598, 608, 591, 600, 612, 614, 615, 615]
```

2026-12-04 633 → 2027-01-02 615（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4a36fe4fe042` · [字段定义](../../DATASET.md)*
