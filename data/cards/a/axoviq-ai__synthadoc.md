# axoviq-ai/synthadoc

⭐ 2,355 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**自托管知识编译器：将文档合成为带引文的 LLM wiki**

读取 PDF、Office 文件、网页、图片、视频等源文档，用 LLM 在摄取时合成为本地 Markdown wiki：自动生成交叉引用、检测矛盾与孤儿页，每条声明带 `^[file:L-L]` 出处并可核验。提供 CLI、Web UI、Obsidian 集成、12 工具 MCP 服务器、REST API 与 Python SDK；v1.6.0 起支持团队登录、四种角色与 HTTPS。采用 AGPL-3.0 许可，可通过 pip 或 Docker 运行，需要 Python 3.11 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄取时编译知识并生成逐行引用，支持引用忠实性检查
- 九个对话式维护工作流：矛盾、孤儿页、失效引用、陈旧页重摄取等，支持 diff 预览与回滚
- 不可变 audit.db 审计追踪，记录来源哈希、token 数与成本事件
- 混合关键词与语义检索、知识图谱聚类、可恢复任务队列

## 适用场景

- 为团队搭建保持准确并可持续维护的内部知识库
- 合规敏感场景下将知识库保留在本地并留存审计记录
- 通过 MCP 让 AI 助手按工具调用方式查询 wiki
- 在 Obsidian 或任意 Markdown 生态中管理文献资料

## 场景标签

`知识库管理` `知识图谱` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L47: |**Open and integrable**|Full REST API, a 12-tool MCP server, hooks, Docker image, single-zip backup and restore, p

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1920 --> 2394
    line [1959, 1960, 1961, 1962, 1963, 1964, 1965, 1966, 1964, 1965, 1969, 1967, 1993, 2023, 2048, 2072, 2099, 2124, 2194, 2344, 2355, 2355]
```

2026-12-03 1,959 → 2027-01-02 2,355（+396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9aedf17761ee` · [字段定义](../../DATASET.md)*
