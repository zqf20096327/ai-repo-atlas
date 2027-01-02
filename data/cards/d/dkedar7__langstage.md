# dkedar7/langstage

⭐ 12 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dkedar7/langstage) · [官网](https://dkedar7.github.io/langstage-docs/) · 个人维护

**为 LangGraph agent 提供自托管聊天工作台的 Web 界面**

面向 LangGraph 与 deepagents agent 的 Web 工作台：加载任意 LangGraph 编译图，通过 SSE 流式对话、工具调用可视化、推理过程展示，并提供工作区文件浏览器、Canvas 报告面板、Kanban 异步任务板与人机协作中断审批。FastAPI 后端 + React 前端，pip 安装，支持 `langstage.toml` 与 `LANGSTAGE_*` 环境变量配置，自动附加 SQLite checkpointer 使历史与待审中断可跨重启保留，另有 CLI 检查命令供 CI 门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载任意 LangGraph `CompiledGraph`，多 agent 路由流式开箱可用
- Kanban 任务板支持委派后台任务与 human-in-the-loop 审批
- 自动附加 SQLite checkpointer，历史与中断状态跨重启保留
- `langstage check` 提供 CI 就绪门禁与机器可读 JSON 输出

## 适用场景

- 为已有 LangGraph agent 搭建自托管聊天界面
- 通过任务板把任务委派给后台 agent 并跟踪流转
- 在 CI 中校验 agent 可加载、Canvas 已接线等就绪状态

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **The web stage for your LangGraph agent.** A chat workspace for LangGraph and deepagents agents — real-time streami
> L17: langstage is the web stage (and namesake) of the **LangStage family**: write your agent once — any LangGraph `Compi

## 星数曲线

```mermaid
xychart-beta
    title "dkedar7/langstage 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-27", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `25fe083cdfcf` · [字段定义](../../DATASET.md)*
