# WingedGuardian/GENesis-AGI

⭐ 105 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/WingedGuardian/GENesis-AGI) · [官网](https://discord.com/invite/Zkc3XMQpJX) · 个人维护

**个人 AGI 认知架构：自主思考并主动执行任务**

Genesis 是一个开源个人 AGI 认知架构，以 Claude Code 为推理引擎，围绕其构建编排层：双 ego 自主循环每五分钟读取信号并自主提出工作、4 层混合记忆（SQLite + Qdrant）、闭环学习（结果分类与过程抽取）、按动作类别授予并可撤销的 earned autonomy。内置 150+ 工具（浏览器自动化、研究、邮件分诊、基础设施监控等），通过 Telegram 通道做主动通知与审批。不训练模型权重；必须联网使用云 LLM API；需专用 Linux 主机与至少一个 LLM provider key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自主认知循环：双 ego 架构按自身节奏提出工作，经审批门执行
- 4 层记忆：SQLite + Qdrant 混合检索，跨会话持久化
- earned autonomy：按动作类别授予信任，失败降低信任等级
- 150+ 开箱工具与 Telegram 主动通知/审批通道

## 适用场景

- 让 agent 持续积累我的项目上下文并自主推进研究、邮件等任务
- 在我不在时让它思考、监控并主动汇报重要事项
- 自托管一个可扩展的持久化个人 agent 系统

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Run your own personal AGI.** Genesis is a complete, open cognitive architecture—clone it, run your own instance, 
> L35: - A new kind of model. Reasoning runs on Claude Code and routed LLM providers. Genesis is the orchestration around 
> L67: - **Autonomous cognitive cycle** — a dual-ego architecture that wakes up, assesses the situation, proposes actions,

## 星数曲线

```mermaid
xychart-beta
    title "WingedGuardian/GENesis-AGI 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-20", "2026-11-30", "2026-12-02"]
    y-axis "stars" 98 --> 106
    line [99, 100, 103, 102, 103, 105, 105]
```

2026-10-30 99 → 2026-12-02 105（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a562243cf336` · [字段定义](../../DATASET.md)*
