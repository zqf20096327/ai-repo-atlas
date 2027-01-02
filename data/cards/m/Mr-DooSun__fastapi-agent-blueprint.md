# Mr-DooSun/fastapi-agent-blueprint

⭐ 34 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Mr-DooSun/fastapi-agent-blueprint) · 个人维护

**给 AI coding agent 团队用的 FastAPI 后端蓝图与协作规范**

一个 FastAPI 后端项目模板（template），采用 DDD 四层架构，内置 Router→Service→Repository 结构、自动领域注册、CRUD 基类、Taskiq 后台任务、NiceGUI 管理 UI、JWT/RBAC 与 OpenTelemetry 等运维能力，可选 SQL/DynamoDB/对象存储/向量存储适配器，默认 SQLite+InMemory 本地起步。配套一套 AI 协作 harness：AGENTS.md 规则、任务技能、Claude Code/Codex/Antigravity 的计划-执行-审查工作流与 CI 检查。附文档上传-检索-引用回答的 RAG 示例流水线，默认使用 stub 嵌入与模板回答，不调用外部模型。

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

- DDD 四层后端模板：Router→Service→Repository、自动领域注册、可复用 CRUD 基类
- AI 协作 harness：AGENTS.md 规则、任务技能、/plan-feature 与 /execute-plan 工作流
- 共享 RAG 流水线（文档上传、分块、嵌入、检索、带引用回答），默认 stub 不调外部模型
- 可选 MCP server 让 AI 客户端读取文档并分类文本（默认关闭）

## 适用场景

- 用 Claude Code/Codex 等编码工具协作开发 FastAPI 多领域后端
- 从本地 SQLite 起步、按需接入数据库/向量存储等基础设施的后端项目
- 需要 API + 后台 worker + 管理 UI 的团队后端骨架
- 为文档问答搭建带引用的 RAG 流水线示例

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L12:  A FastAPI backend blueprint for teams building with AI coding agents.
> L26: |Domain logic shared by HTTP APIs, background tasks, and an admin UI. Optional AI and infrastructure adapters let y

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fdc9f748f3af` · [字段定义](../../DATASET.md)*
