# cognisrun/cognis

⭐ 20 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/cognisrun/cognis) · [官网](https://docs.cognis.run/) · 个人维护

**自托管 Agent 工作区：让 AI agent 执行真实工作并协作**

部署在自己基础设施上的多服务 Agent 平台，由控制器（用户、agent、工作流、路由、UI）与执行器（shell、浏览器、LSP、MCP、可选本地推理）分离构成。Agent 产出带版本与评论的文档、看板与小应用（数据存于对象存储与 DuckDB）；工作流可混用确定性工具调用与 agent 步骤以控制 token 消耗；配备 Intaris 护栏与 Mnemory 记忆两个伴随服务。安装依赖 Git 与 Docker Compose，支持 Python、Homebrew 等替代方式，面向个人到团队的自托管使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制器/执行器分离架构：工具在数据所在处执行
- Agent 步骤仅在需要判断处运行，未变更的定时检查不启动模型
- 作为 OpenAI 兼容代理工作，按任务/会话展示成本明细
- 支持 Signal、iMessage（经 BlueBubbles）等消息渠道与移动端应用

## 适用场景

- 自托管私有多 agent 工作区管理个人或家庭事务
- 定时运行混合确定性步骤与 agent 步骤的工作流
- 团队共享 agent、文档与知识库协作完成任务

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A self-hosted workspace where AI agents do real work.** Think of a private
> L40: - **Your models, costs under control.** OpenAI, Anthropic,
> L157: Cognis separates the **controller** from **executors**. The controller is the brain: it owns users, agents, conver

## 星数曲线

```mermaid
xychart-beta
    title "cognisrun/cognis 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-10 20 → 2026-12-12 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f703d550bd5c` · [字段定义](../../DATASET.md)*
