# blazickjp/arxiv-mcp-server

⭐ 3,360 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/blazickjp/arxiv-mcp-server) · [官网](https://www.pulsemcp.com/servers/blazickjp-arxiv-mcp-server) · 个人维护

**面向 MCP agent 的本地 arXiv 文献服务器**

以 stdio 运行的本地 MCP 服务器，为 AI 客户端提供 arXiv 文献工作流：搜索、下载并转为本地 Markdown、按节读取作者提交的原始 LaTeX、从 arXiv 元数据导出 BibTeX、建立磁盘上的主题订阅，共暴露 19 个工具。论文保存在本地目录，搜索为可选环节。默认通过 uvx 安装运行，另为 Claude Desktop 提供 macOS 打包扩展，语义检索功能需 [pro] 扩展。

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

- 19 个工具覆盖搜索、下载、分节读取 LaTeX、BibTeX 导出与主题订阅
- 原始 LaTeX 分节读取与本地磁盘存储论文
- 支持 Claude Code、Codex、Kiro 等客户端的插件化安装
- semantic_search 与 reindex 需 [pro] 扩展

## 适用场景

- 让 Claude Code 等 MCP 客户端检索和分节精读 arXiv 论文
- 从 arXiv 元数据批量导出 BibTeX 引用
- 按主题订阅跟踪新论文并定期检查更新

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: A local MCP server for agent literature work. The differentiator is original-LaTeX section reads, BibTeX from arXiv
> L44: Search, source retrieval, citation graphs, and downloads call their respective external services. What stays local 

## 星数曲线

```mermaid
xychart-beta
    title "blazickjp/arxiv-mcp-server 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3296 --> 3365
    line [3301, 3305, 3306, 3313, 3315, 3317, 3320, 3324, 3325, 3332, 3336, 3338, 3339, 3340, 3342, 3344, 3346, 3347, 3348, 3349, 3350, 3353, 3356, 3358, 3360]
```

2026-11-27 3,301 → 2026-12-26 3,360（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9ac8331638b6` · [字段定义](../../DATASET.md)*
