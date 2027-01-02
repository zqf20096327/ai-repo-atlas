# dorylab/dory

⭐ 523 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dorylab/dory) · [官网](https://getdory.dev) · 组织维护 · 中文 README

**面向开发者的数据工作区：SQL 客户端与 AI 代理协作**

Dory 是一个数据分析工作区，提供数据库浏览器、多标签 SQL 编辑器、结果图表导出与 schema 图；对 ClickHouse 另有慢查询监控和用户/权限管理。Work 区可让 AI 代理基于项目知识库中的指标定义生成报告图表，代理可在 SQL 工作区留下查询供人接手。桌面端支持 Homebrew、安装包与 AppImage/.deb 安装，另有 Docker Compose 自托管部署，通过 DORY_AI_PROVIDER 选择模型服务商，并提供 MCP 接口供 Codex CLI、Claude Code 等外部代理只读访问数据库连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多标签 SQL 编辑器、schema 图与结果图表导出
- ClickHouse 深度集成：慢查询监控、用户/角色/集群权限管理
- 代理基于项目知识库中的指标定义生成报告
- MCP 接口让 Codex CLI/Claude Code 复用已配置的数据库连接（只读 SQL）

## 适用场景

- 日常浏览数据库、写查询、出图表
- 让 AI 代理按团队指标口径出分析报告，再手动核对调整 SQL
- 把已有数据库连接开放给本地 CLI 代理做只读探索
- Docker Compose 自托管部署数据工作区

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: Use Dory as your everyday SQL client to explore databases, run queries, and chart the results. In Work, you can als
> L104: Codex CLI, Claude Code, and other MCP clients can use the database connections you’ve already set up in Dory. An a
> L152: Use `DORY_AI_PROVIDER` to select OpenAI, Anthropic, Google Gemini, Qwen, xAI, or an OpenAI-compatible service. See

## 星数曲线

```mermaid
xychart-beta
    title "dorylab/dory 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 311 --> 542
    line [330, 332, 333, 336, 338, 340, 345, 350, 352, 353, 360, 386, 411, 444, 503, 517, 523, 523]
```

2026-12-04 330 → 2027-01-02 523（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `5758555bd3e6` · [字段定义](../../DATASET.md)*
