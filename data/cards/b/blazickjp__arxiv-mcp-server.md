# blazickjp/arxiv-mcp-server

⭐ 3,369 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/blazickjp/arxiv-mcp-server) · [官网](https://www.pulsemcp.com/servers/blazickjp-arxiv-mcp-server) · 个人维护

**给 AI agent 提供本地 arXiv 文献工作流的 MCP 服务器**

本地运行的 MCP 服务器，默认经 stdio 与 MCP 客户端连接，暴露 19 个工具覆盖文献工作闭环：检索 arXiv、下载并转换为本地 Markdown、按大纲逐节读取作者提交的原始 LaTeX、从 arXiv 元数据导出 BibTeX、获取引用图谱、以及在磁盘上保存主题订阅并轮询新论文。论文文件保留在本地目录，搜索为可选环节。通过 uvx 安装，也可作为 Claude Desktop 扩展包安装，需要 CPython 3.11.x。语义检索与本地索引需 [pro] 附加功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个工具覆盖 paper ID → 大纲 → 单节读取 → 引用的工作流
- 读取作者提交的原始 LaTeX 分节内容（bouded 读取）
- 从 arXiv 权威元数据导出 BibTeX 与引用图谱
- 本地主题订阅 watch/check 轮询新论文

## 适用场景

- 让 MCP 客户端帮我检索并逐节精读 arXiv 论文
- 写综述时批量导出论文的 BibTeX 引用
- 订阅研究主题并定期检查新论文

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: A local MCP server for agent literature work. The differentiator is original-LaTeX section reads, BibTeX from arXiv
> L44: Search, source retrieval, citation graphs, and downloads call their respective external services. What stays local 
> L172: The server currently exposes 19 tools.

## 星数曲线

```mermaid
xychart-beta
    title "blazickjp/arxiv-mcp-server 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3312 --> 3374
    line [3317, 3320, 3324, 3325, 3332, 3336, 3338, 3339, 3340, 3342, 3344, 3346, 3347, 3348, 3349, 3350, 3353, 3356, 3358, 3360, 3362, 3363, 3367, 3368, 3369]
```

2026-12-03 3,317 → 2027-01-01 3,369（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ff9fc25b2ccc` · [字段定义](../../DATASET.md)*
