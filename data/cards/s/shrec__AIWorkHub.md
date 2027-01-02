# shrec/AIWorkHub

⭐ 13 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shrec/AIWorkHub) · [官网](https://shrec.github.io/AIWorkHub/) · 组织维护

**VS Code/MCP 控制平面：以任务卡与评审闭环管理多模型编程 agent**

AIWorkHub 是 VS Code 扩展与 stdio MCP 服务器，将大型项目拆分为带验收标准与写入范围的任务卡，按成本与历史表现把卡片路由给 Claude Code、Codex CLI、Copilot 托管模型、DeepSeek、GLM、Grok 等 worker；变更先过机械门禁与测试，再由独立的正确性/安全/质量评审读码，管理器据此接受或退回。worker 运行于 AppContainer/Landlock 沙箱，仓库本地保存 .aiworkhub/ 状态，无云账户。要求 Python 3.12+ 与 VS Code 1.93+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务 DAG、并行波次与并发上限的任务卡编排
- 38 种查询模式的仓库本地 Source Graph 代码索引与 hash 校验语义编辑
- 门禁优先+独立评审 lens 的接受/退回闭环与 NeedFix 台账
- Windows AppContainer / Linux Landlock 沙箱与显式写范围

## 适用场景

- 把大项目拆成任务卡并行交给多个模型 worker 完成
- 按成本路由：简单卡片给便宜模型、评审给高端模型
- 用沙箱与写范围限制 worker 可触碰的文件
- 持久化会话记忆与经验教训传给后续任务

## 场景标签

`多智能体` `编码 Agent` `代码审查` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L37: AIWorkHub is a VS Code extension and an MCP server. You talk to one **manager**
> L6:  An open-source control plane for multi-model AI coding agents: it splits a large project into work cards, sends eac

## 星数曲线

```mermaid
xychart-beta
    title "shrec/AIWorkHub 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8e3561ba4d79` · [字段定义](../../DATASET.md)*
