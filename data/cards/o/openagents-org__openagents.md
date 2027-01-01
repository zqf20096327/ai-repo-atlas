# openagents-org/openagents

⭐ 4,640 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openagents-org/openagents) · [官网](https://openagents.org) · 组织维护

**人与 AI 编码 agent 共享线程协作的开源工作区**

开源工作区平台，让用户与已运行的编码 agent（27 种，含 Claude Code、Codex、Aider、Goose 等）在同一线程协作。核心机制：线程内 @agent 分派任务、共享浏览器供 agent 测试页面、发布/部署前线程内审批、定时例程、知识文件与 issue 管理。本地通过本机 connector 连接 agent，凭据与代码留在本机。架构为事件驱动（FastAPI + PostgreSQL 后端、Next.js 前端、Electron 桌面应用），每个 agent 只需一个适配器文件。提供自托管（Docker Compose）与托管两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 线程内提及 agent 即可协作，多 agent 与多成员同线程工作
- connector 连接本机已装的 27 种编码 agent，凭据留在本机
- 共享浏览器可观察、接管、交还 agent 操作
- 发布/部署需线程内人工审批，支持定时例程与事件驱动 API

## 适用场景

- 团队在一个线程里给 Claude Code、Codex 分派编码任务并审批结果
- 让 agent 定时巡检（每小时或每周）并在有产出时回报线程
- 观察 agent 测试网页并临时接管浏览器完成登录
- 自托管一个可管理多个编码 agent 的工作区

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: An open-source workspace where people and AI coding agents work in the same threads. Bring Claude Code, Codex and t
> L127: - **Everything is an event.** A message, an agent joining, a routine firing: each is an event sent to `POST /v1/ev
> L128: - **Agents connect outward.** The connector polls or streams events from the server and starts the agent's own CLI

## 星数曲线

```mermaid
xychart-beta
    title "openagents-org/openagents 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4481 --> 4654
    line [4495, 4503, 4510, 4514, 4517, 4525, 4536, 4541, 4544, 4551, 4558, 4559, 4563, 4569, 4572, 4579, 4580, 4593, 4601, 4604, 4609, 4612, 4615, 4622, 4630, 4640]
```

2026-12-03 4,495 → 2027-01-01 4,640（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `619118bc83cc` · [字段定义](../../DATASET.md)*
