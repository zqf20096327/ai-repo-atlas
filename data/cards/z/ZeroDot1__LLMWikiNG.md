# ZeroDot1/LLMWikiNG

⭐ 44 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/ZeroDot1/LLMWikiNG) · 个人维护

**自托管知识库平台：以 Markdown 存储、由 AI 维护的团队 wiki**

基于 Karpathy LLM Wiki Pattern 的自托管知识管理应用，面向组织、高校与研究环境的团队和管理员。三层架构：raw/ 归档原始文档，wiki/ 存放 LLM 维护的互链 Markdown，CLI（wiki.sh）与 agent 配置定义工作流。提供 Web UI（FastAPI）、REST API 与 MCP 接口；写入采用 OKF v0.3 元数据模型，搜索基于 BM25/FTS5 与嵌入同步。支持用户管理、API-Key/MCP-Key、审计日志、备份、版本历史（最多 30 个快照）。AI 摘要在无模型时可回退为确定性抽取式摘要；PDF 导出需可选依赖 weasyprint。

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

- wiki.sh CLI 覆盖 init/ingest/search/lint/sync/export/history 等操作
- Web 界面含双模式编辑器、离线知识图谱（Barnes-Hut 物理、懒加载）
- REST API 与 MCP 接口供 AI agent 读写；API-Key 与按用户 MCP-Key 管理
- SQLite 审计日志、服务器备份、无 Git 的日期版本历史

## 适用场景

- 团队内部自托管 wiki 与文档归档
- 让 AI agent 通过 MCP 接口维护和检索知识库
- 从网页、文件、文本批量摄取资料生成带来源引用的 wiki 页面

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: LLMWikiNG is a self-hosted knowledge management application for teams and administrators in organizations, universit
> L65: * **⚙️ Settings & Keys Management**: Central configuration page with tabs for language selection, **Appearance (Dar

## 星数曲线

```mermaid
xychart-beta
    title "ZeroDot1/LLMWikiNG 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-12 44 → 2026-12-11 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `12bcf18aa3d0` · [字段定义](../../DATASET.md)*
