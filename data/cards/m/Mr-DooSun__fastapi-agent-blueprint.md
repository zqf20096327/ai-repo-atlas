# Mr-DooSun/fastapi-agent-blueprint

⭐ 32 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Mr-DooSun/fastapi-agent-blueprint) · 个人维护

**供团队用 AI 编码工具开发的 FastAPI 后端蓝图与协作规范**

一个 FastAPI 后端项目模板，采用 DDD 四层结构，内置 JWT/RBAC 认证、Taskiq 后台任务、NiceGUI 管理界面、SQLAlchemy/Alembic 数据层，以及可复用的文档问答 RAG 流水线（默认使用关键词嵌入与模板回答的 stub，真实模型调用需安装 pydantic-ai extra 并配置 LLM_PROVIDER 等凭据）。配套 AI 协作 harness：AGENTS.md 共享规则、任务技能、/plan-feature 与 /execute-plan 工作流，规范 Claude Code、Codex、Antigravity 等编码工具对本仓库的修改。通过 git clone 加 make quickstart 本地运行，无需 Docker 或数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DDD 四层域结构，Router→Service→Repository 与自动域注册、CRUD 基类
- 可复用 RAG 流水线：上传、分块、嵌入、检索、带引用回答
- AI 协作 harness：AGENTS.md 规则、任务技能与计划/执行分离工作流
- SQLite+InMemory 起步，基础设施经适配器按需接入

## 适用场景

- 为多业务域的后端项目选取带 API+worker+admin 的起点模板
- 让团队成员用 Claude Code/Codex 在同一套仓库约定下协作开发
- 本地演示 JWT 认证与带引用的文档问答流程

## 场景标签

 · 领域:软件开发/后端蓝图

## 证据(README 行号)

> L12:  A FastAPI backend blueprint for teams building with AI coding agents.
> L26: |Domain logic shared by HTTP APIs, background tasks, and an admin UI. Optional AI and infrastructure adapters let y
> L111: ## AI collaboration harness

## 星数曲线

```mermaid
xychart-beta
    title "Mr-DooSun/fastapi-agent-blueprint 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-12-09", "2026-12-10"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-11 30 → 2026-12-10 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `27018b807e99` · [字段定义](../../DATASET.md)*
