# hunter-heidenreich/academic-tools-mcp

⭐ 10 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/hunter-heidenreich/academic-tools-mcp) · 个人维护

**为 LLM agent 提供学术文献查询/阅读/交叉引用的 MCP 服务器**

基于 FastMCP 构建的 MCP 服务器，向 LLM agent 提供标识符路由的文献工具：按 arXiv ID、DOI、PMID/PMCID、OpenAlex ID 等 12 个数据源查询元数据、作者、摘要、引用、BibTeX，逐节读取全文，探索引用图，检索 Papers with Code 上的代码与基准，并与 Wikipedia 交叉引用。内置本地缓存、请求合并与重试机制。需 Python 3.11+ 与 uv，无需 API key 即可起步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标识符路由：arXiv/DOI/PMID/PMCID/OpenAlex ID 统一入口，自动分发到 12 个数据源
- 本地缓存、请求合并（single-flight）与按 Retry-After 透明重试
- 支持批量元数据获取（单次上限 100）与引用图增强
- PDF 下载管线及 arXiv/bioRxiv/Europe PMC 的 HTML/JATS 快速路径

## 适用场景

- 让 Claude Code 等 MCP 客户端查询论文元数据与 BibTeX
- agent 批量 enrich 引用图的元数据
- 下载并逐节阅读开放获取论文全文
- 查找论文对应的代码仓库与基准结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: An MCP server that gives LLM agents lean, focused tools for working with academic papers. Built on FastMCP.
> L24: ### Connect to Claude Code (or any MCP client)

## 星数曲线

```mermaid
xychart-beta
    title "hunter-heidenreich/academic-tools-mcp 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `50e2e17f5860` · [字段定义](../../DATASET.md)*
