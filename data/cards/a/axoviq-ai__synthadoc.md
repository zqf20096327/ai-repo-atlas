# axoviq-ai/synthadoc

⭐ 2,194 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/axoviq-ai/synthadoc) · [官网](https://axoviq.com/resources/synthadoc) · 组织维护

**自托管知识编译器：把文档编成可溯源、可维护的 LLM wiki**

读取 PDF、Office 文件、网页、视频等原始文档，用 LLM 在摄取时编译为持久化 Markdown wiki：自动构建交叉引用、检测并暴露矛盾、标记孤儿页，每条声明带 ^[file:L-L] 行级引用并可按需核验。内置不可变 audit.db 审计日志、成本软警告与硬闸、三级缓存与九个会话式维护工作流（预览 diff、确认写入、可回滚）。提供 REST API、12 工具 MCP 服务器、CLI、Obsidian 与 Web UI 四种接口；v1.6.0 起支持登录、四角色与 HTTPS 的团队共享，本地优先，AGPL-3.0 许可。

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

- 摄取时编译：每条声明带 ^[file:L-L] 行级引用与支持性核验
- 九个会话式维护工作流（矛盾/孤儿/断链解析），预览 diff 后写入、可回滚
- 12 工具 MCP 服务器、REST API、Docker 镜像与 Obsidian 集成
- 跨 wiki 查询与知识图谱集群视图（5,000 页 wiki 约 6 秒打开）

## 适用场景

- 把积累的 PDF/网页/视频资料编译成可溯源的个人研究 wiki
- 企业内网部署合规敏感知识库，留存审计与成本记录
- 团队按 viewer/contributor/operator/admin 角色共享同一 wiki
- 通过 MCP 客户端和 CLI 自动化摄取与维护任务

## 场景标签

`知识库管理` `知识图谱` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L33: Synthadoc reads your raw source documents — PDFs, spreadsheets, PPTs, web pages, images, videos, Word files, TXTs, 
> L43: |**A wiki that maintains itself**|Nine conversational maintenance workflows: contradiction, orphan, broken-citation
> L51: For the capability-by-capability comparison with typical RAG, Gemini Notebook (formerly NotebookLM) and Notion AI, 

## 星数曲线

```mermaid
xychart-beta
    title "axoviq-ai/synthadoc 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1935 --> 2217
    line [1960, 1958, 1959, 1960, 1961, 1962, 1963, 1964, 1965, 1966, 1964, 1965, 1969, 1967, 1993, 2023, 2048, 2072, 2099, 2124, 2194]
```

2026-11-29 1,960 → 2026-12-28 2,194（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `7641d1f06fde` · [字段定义](../../DATASET.md)*
