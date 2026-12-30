# blazickjp/arxiv-mcp-server

⭐ 3,367 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/blazickjp/arxiv-mcp-server) · [官网](https://www.pulsemcp.com/servers/blazickjp-arxiv-mcp-server) · 个人维护

**为 agent 提供本地 arXiv 文献工作的 MCP 服务器**

以 stdio 方式本地运行的 MCP 服务器，围绕论文 ID → 大纲 → 单节阅读 → 引文的文献工作流提供 19 个工具：arXiv 搜索、论文下载转 Markdown、LaTeX 原文分节读取、从 arXiv 元数据导出 BibTeX、引文图谱（Semantic Scholar）与主题订阅警报。论文保存在本地磁盘，搜索为可选项；语义搜索与索引需 [pro]。默认经 uvx 安装，支持 Claude Code、Codex、Kiro 等客户端的插件集成。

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

- 19 个 MCP 工具覆盖搜索、下载、分节阅读、引文导出与主题订阅
- author-submitted LaTeX 分节读取与本地 Markdown 转换
- 主题订阅存储在本地，check_alerts 增量检查新论文
- 同时打包 Claude Code 与 Codex 插件清单及研究技能 SKILL.md

## 适用场景

- 让 MCP 客户端搜索并分节精读 arXiv 论文
- 批量导出 arXiv 论文的 BibTeX 引文
- 持续监控某研究主题的新论文并生成警报
- 在本地磁盘维护个人论文库并做语义检索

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3308 --> 3372
    line [3313, 3315, 3317, 3320, 3324, 3325, 3332, 3336, 3338, 3339, 3340, 3342, 3344, 3346, 3347, 3348, 3349, 3350, 3353, 3356, 3358, 3360, 3362, 3363, 3367]
```

2026-12-01 3,313 → 2026-12-30 3,367（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b4296f5b420e` · [字段定义](../../DATASET.md)*
