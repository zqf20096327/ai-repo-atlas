# takashiishida/arxiv-latex-mcp

⭐ 154 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/takashiishida/arxiv-latex-mcp) · 个人维护

**让 Claude Desktop/Cursor 等 MCP 客户端读取 arXiv 论文 LaTeX 源码的服务器**

一个 MCP 服务器，基于 arxiv-to-prompt 获取 arXiv 论文的 LaTeX 源码，供 Claude Desktop、Claude Code、Cursor 等 MCP 客户端调用，使 LLM 以 LaTeX 原始代码理解公式而非依赖 PDF。提供五个工具：获取全文 LaTeX、摘要、章节列表、指定章节，以及按主题/标题/作者/分类/日期检索论文。支持 .mcpb 桌面扩展与 uvx/pip 安装，内置 7 天 TTL 缓存机制，可用环境变量控制缓存开关与位置，检索请求带三秒限流。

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

- 五个 MCP 工具：全文 LaTeX、摘要、章节列表、指定章节、论文检索
- 支持按分类、日期范围过滤检索，默认返回 10 篇最多 50 篇
- 缓存复用已下载论文，未加版本号的 ID 超 7 天重新下载
- 提供 .mcpb 桌面扩展，支持 macOS/Windows/Linux

## 适用场景

- 让 Claude Desktop 精确解读公式密集的 arXiv 论文
- 按主题或作者检索 arXiv 论文后再提问
- 阅读论文特定章节而不下载整篇 PDF

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: An MCP server that enables Claude Desktop, Claude Code, Cursor, or other MCP clients to directly access and process 
> L11: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "takashiishida/arxiv-latex-mcp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 151 --> 155
    line [152, 153, 154, 154]
```

2026-12-04 152 → 2027-01-02 154（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6c8c228f29c2` · [字段定义](../../DATASET.md)*
