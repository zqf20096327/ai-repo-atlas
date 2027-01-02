# Mr-DooSun/fastapi-agent-blueprint

⭐ 34 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Mr-DooSun/fastapi-agent-blueprint)

**供人机协作开发的 FastAPI 后端模板：API/任务/管理台**

一个 FastAPI 后端项目模板，将 HTTP API、Taskiq 后台任务与 NiceGUI 管理界面建立在同一业务逻辑层上，采用 Router→Service→Repository 分层与依赖注入。内置带引用的 RAG 管线、多 agent 示例、AI 调用日志和可选 MCP 服务器；本地以 SQLite、内存服务与 stub 模型启动，无需 Docker 或 API key。仓库内写入供 Claude Code 与 Codex 共用的指令与 17 个任务技能，部分规则由 commit hooks 与 CI 强制执行，并提供 Antigravity 配置。MIT 许可。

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

- 一套业务逻辑同时服务 API、后台任务与管理页面
- RAG 管线带引用出处，默认 stub 模型无需 API key
- 共享指令与 17 个任务技能，Claude Code/Codex 共用，部分由 CI 强制
- 可替换接入 PostgreSQL/MySQL/S3/SQS 与真实模型（pydantic-ai extra）

## 适用场景

- 搭建带后台任务和管理界面的多领域 FastAPI 后端
- 团队希望 AI 辅助修改代码时遵循统一仓库规则
- 在本地无基础设施环境下先行开发，再替换真实模型与数据库

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5:  A FastAPI backend that people and AI coding agents can build on together.
> L30: - **AI features to build on.** A reusable RAG pipeline with citations, a multi-agent
> L32: - **Rules your coding agent can follow.** Shared instructions and 17 task skills for

## 星数曲线

```mermaid
xychart-beta
    title "Mr-DooSun/fastapi-agent-blueprint 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 30 --> 35
    line [31, 32, 31, 34, 34]
```

2026-12-04 31 → 2027-01-02 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `85969482ca8e` · [字段定义](../../DATASET.md)*
