# TulipFarm/tulipfarm

⭐ 25 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/TulipFarm/tulipfarm) · [官网](https://tulipfarm.ai) · 组织维护

**自托管工作区：AI 代理操作共享记录前需人工审批**

开源自托管的 AI 代理工作区，将业务记录（Tables）、知识文件、任务与工作流放在同一空间。用户为代理配置指令、模型、技能与允许的动作，代理提出的记录变更或邮件等动作可配置为需人工批准。架构为 TypeScript monorepo，依赖 PostgreSQL（pgvector）、Temporal 与对象存储，通过 Docker Compose 启动，MIT 许可，自托管版无官方支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理动作审批机制：记录更新、发邮件等可设为需人工确认
- Tables/Tasks/Workflows/Skills 的组织方式，支持导入 SKILL.md 包
- 内置 Slack、Google Workspace、GitHub、Atlassian 连接及 351 个 MCP 应用目录
- Soul 提供 Git 支持的表与代理定义版本历史

## 适用场景

- 让 AI 代理跟进销售线索，变更先审批后落库
- 在团队内共享记录、知识与自动化工作流
- 通过 Slack 调用代理处理日常运营任务

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Build and run your business operations with AI.** Start with one process, then reuse the same records, knowledge a
> L35: `tulipfarm web` starts TulipFarm at `http://127.0.0.1:3080` by default, signs you in locally, and opens it in your 
> L54:   A["Assign a task to an agent"] --> B["Agent proposes a change"]

## 星数曲线

```mermaid
xychart-beta
    title "TulipFarm/tulipfarm 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12 --> 26
    line [13, 14, 17, 20, 23, 25]
```

2026-10-18 13 → 2026-12-25 25（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f74b29e05946` · [字段定义](../../DATASET.md)*
