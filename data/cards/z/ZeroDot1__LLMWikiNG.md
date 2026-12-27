# ZeroDot1/LLMWikiNG

⭐ 44 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/ZeroDot1/LLMWikiNG) · [官网](https://zerodot1.github.io/LLMWikiNG/) · 个人维护

**自托管 AI 维护的本地 Markdown 知识库平台**

面向组织、高校与科研环境的自托管知识管理应用：以可读 Markdown 存储词条、归档原始来源文档，提供 Web UI、REST API 与 MCP 接口供人和 AI agent 读写。采用 OKF v0.3 元数据模型与 Matrix 索引，CLI（wiki.sh）覆盖初始化、摄取、搜索、导出、备份、自更新等操作。摄取摘要使用所配置的语言模型生成，无模型时回退为确定性抽取式摘要；词条含来源引用区、版本历史（每页最多 30 版）、基于 SQLite 的审计日志与用户/API-Key/MCP-Key 管理。以 start.sh 启动 FastAPI/Uvicorn 服务运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ollama 作为语言模型后端，摘要生成无模型时回退确定性抽取式摘要
- 提供 Web UI、REST API 与 MCP 三种访问接口，供人和 AI agent 使用
- CLI wiki.sh 覆盖摄取、BM25 全文搜索、lint 健康检查、备份与一键自更新
- 用户管理、API-Key/MCP-Key 权限编辑与 SQLite 审计日志（可导出 JSON/CSV）

## 适用场景

- 团队在本地自托管知识库并让 AI agent 协助维护词条
- 把文章、PDF、网页归档为带来源引用的结构化 wiki 页面
- 通过 MCP 接口让 Claude、Cursor 等 agent 远程访问和更新知识库
- 需要审计日志、备份与用户权限控制的组织知识管理

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: LLMWikiNG is a self-hosted knowledge management application for teams and administrators in organizations, universit
> L31: * `./wiki.sh ingest ` – Reads and archives a source, creates/updates a wiki page with a model-generated summary whe
> L62: * **⚙️ Settings & Keys Management**: Central configuration page with tabs for language selection, **Appearance (Dar

## 星数曲线

```mermaid
xychart-beta
    title "ZeroDot1/LLMWikiNG 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-28 44 → 2026-12-27 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `37e1089c5d09` · [字段定义](../../DATASET.md)*
