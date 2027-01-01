# ZeroDot1/LLMWikiNG

⭐ 44 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ZeroDot1/LLMWikiNG) · [官网](https://zerodot1.github.io/LLMWikiNG/) · 个人维护

**自托管 Wiki 平台：AI 辅助维护、浏览器即可管理**

基于 Karpathy LLM Wiki Pattern 的自托管知识管理应用，面向组织、高校与科研环境的团队和管理员。原始文档归档于 raw/ 目录，摄取后生成 Markdown 结构化 Wiki 页面并附来源引用；采用 OKF v0.3 元数据模型与 Matrix（FTS5）索引。提供 wiki.sh CLI、FastAPI Web 界面、REST API 与 MCP 接口，支持全文检索、知识图谱、版本历史、用户与 API-Key 管理、备份及邮件周报。摘要可由配置的本地语言模型生成，或退回确定性抽取式摘要。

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

- CLI（wiki.sh）+ Web UI + REST API + MCP 四类操作接口
- 摄取文档自动生成摘要与来源引用，无模型时使用确定性抽取式摘要
- BM25 全文检索、跨 Wiki 搜索与标签语法（tag:name/#name）
- Canvas 知识图谱、30 版页面历史、服务端备份与审计日志

## 适用场景

- 为团队或科研小组自托管一个可读可编辑的知识库
- 将文章、PDF、网页批量摄取并归档为带来源的 Wiki 页面
- 通过 MCP 接口让 AI agent 读取和更新 Wiki 内容
- 生成每周变更简报并通过 SMTP 邮件分发给成员

## 场景标签

`知识库管理` `知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L7: LLMWikiNG is a self-hosted knowledge management application for teams and administrators in organizations, universit
> L33: * `./wiki.sh ingest ` – Reads and archives a source, creates/updates a wiki page with a model-generated summary whe
> L64: * **[CFG] Settings & Keys Management**: Central configuration page with tabs for language selection, **Appearance (

## 星数曲线

```mermaid
xychart-beta
    title "ZeroDot1/LLMWikiNG 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-02 44 → 2027-01-01 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `e2a6a2c6a771` · [字段定义](../../DATASET.md)*
