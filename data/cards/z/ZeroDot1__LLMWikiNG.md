# ZeroDot1/LLMWikiNG

⭐ 44 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/ZeroDot1/LLMWikiNG) · [官网](https://zerodot1.github.io/LLMWikiNG/) · 个人维护

**自托管 wiki 平台：团队与 AI 代理共同维护的知识库**

基于 Karpathy LLM Wiki Pattern 的自托管知识管理应用，面向组织、高校与科研环境的团队和管理员。原始文档归档于 raw/ 目录，摄入后转为 Markdown 概念页并附来源引用；写入遵循 Open Knowledge Format (OKF) v0.3 元数据模型，检索基于 SQLite FTS5 的 Matrix 索引与 BM25 排名。提供 wiki.sh CLI、FastAPI Web UI、REST API 与 MCP 接口；摘要由配置的语言模型生成，无模型时使用确定性抽取式摘要作为回退，AGPL-3.0 许可。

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

- CLI（wiki.sh）与 Web UI 双入口，含摄入、搜索、lint、导出、版本历史等操作
- REST API 与 MCP 接口供 AI 代理读写与管理 wiki
- 摄入摘要由语言模型生成，无模型时回退为确定性抽取式摘要
- 交互式知识图谱、标签云、跨 wiki 搜索与每周报告邮件推送

## 适用场景

- 团队自托管内部知识库，源文档与 Wiki 页关联留档
- 让 AI 代理通过 MCP 接口维护和更新 wiki 页面
- 归档文章/PDF 并自动生成带来源引用的概念页
- 组织内多 wiki 的全文检索与标签管理

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: LLMWikiNG is a self-hosted knowledge management application for teams and administrators in organizations, universit
> L59:  - **REST API and MCP**: Submit text, supported files, or public web URLs for processing. Ingestion archives the or
> L64: * **[CFG] Settings & Keys Management**: Central configuration page with tabs for language selection, **Appearance (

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `f2c3cf8f1c47` · [字段定义](../../DATASET.md)*
