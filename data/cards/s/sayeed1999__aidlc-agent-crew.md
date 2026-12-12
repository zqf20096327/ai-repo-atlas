# sayeed1999/aidlc-agent-crew

⭐ 4 · Shell · 推送 2026-12-07 · [GitHub](https://github.com/sayeed1999/aidlc-agent-crew) · 个人维护

**为 Claude Code 等编码 Agent 安装九角色多智能体开发流程包**

一组角色文件、技能文件与共享规则（AGENTS.md），不含独立产品本体。通过 install.sh 将九个工作 Agent、编排器与十六个技能安装到 Claude Code、Cursor、VS Code Copilot、OpenCode 等编码客户端，按 product-owner→architect→engineers→qa→ship-check 的固定顺序运行，用户逐步审批需求并执行真实部署；devops Agent 生成 docker-compose.yml，QA 失败按交接单重跑。覆盖范围与未覆盖项（CI、监控等）在 README 中明确列出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个角色 Agent 加编排器与十六个技能，按固定顺序运行
- 安装到 Claude Code、Cursor、VS Code Copilot、OpenCode 等兼容客户端
- devops Agent 为每个目标生成 docker-compose.yml 与 docs/deploy.md
- Agent 无法完成时以 RESULT 块返回 blocker 或交接单，问题统一经编排器问用户

## 适用场景

- 用多角色 Agent 流程把一句话想法推进到 MVP 出货判定
- 在现有编码客户端中固化需求审批与任务交接流程
- 让 QA 失败后的重跑与 ship 检查按交接单闭环

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Nine working agents, an orchestrator, and sixteen skills take an MVP from a one-line idea to a ship decision. This r
> L26: Installs the agents and skills for **Claude Code, Cursor, VS Code Copilot, OpenCode**, and other compatible agents.

## 星数曲线

```mermaid
xychart-beta
    title "sayeed1999/aidlc-agent-crew 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1c0b6d891a76` · [字段定义](../../DATASET.md)*
