# poco-ai/Agentero

⭐ 3,143 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/poco-ai/Agentero) · [官网](https://agentero.app) · 组织维护 · 中文 README

**给科研人员与 Agent 协作的本地文献阅读与笔记工作台**

面向论文阅读场景的桌面科研工作台：内置 PDF 阅读器（批注、划词、双栏解析）、Markdown 双链笔记、公式/表格解析为 Markdown/LaTeX，并把选中原文交给通过 ACP 连接的 Agent 分析。内置 MCP 服务让支持 MCP 的客户端查询本地知识库；提供文献发现（Cool Papers、arXiv Daily、RSS、引用追踪）、Zotero 迁移与 BibTeX 导出、S3 同步。数据以 PDF/Markdown/SQLite 存本地。桌面客户端支持 macOS/Windows/Linux，另提供 Homebrew 安装的 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 连接 Claude Code、OpenCode、Codex 等本机 Agent 协同读 PDF
- 内置 MCP 服务，支持 ChatGPT Web、Claude Desktop 等客户端查询知识库
- 图表/公式/表格解析为 Markdown 与 LaTeX，笔记可跳回原文
- Zotero 迁移、BibTeX 导出、S3 同步与 CLI 批量处理

## 适用场景

- 在一个应用里完成读 PDF、做笔记、让 Agent 分析原文
- 从 Zotero 迁移文献并保留标签与笔记
- 用 arXiv Daily 和引用追踪发现并入库新论文
- 通过 MCP 让其他 AI 客户端查询本地文献库

## 场景标签

`知识库管理` `RAG` `科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  用来找论文、做笔记和跟 Agent 一起读文献的科研工作台
> L52: * **用 ACP 连接 Agent。** 通过 Agent Client Protocol 使用本机上的 Claude Code、OpenCode、Codex 等 Agent，也可以用支持本地模型的 Agent。发送消息时，问题
> L53: * **通过 MCP 访问文献库。** 开启内置的 Model Context Protocol 服务后，可以让 ChatGPT Web、Claude Desktop 等支持 MCP 的客户端查询知识库。不同客户端有各自的连接方式

## 星数曲线

```mermaid
xychart-beta
    title "poco-ai/Agentero 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1882 --> 3245
    line [1995, 2305, 2371, 2433, 2487, 2505, 2534, 2563, 2611, 2643, 2686, 2716, 2727, 2762, 2824, 2900, 2930, 2951, 2959, 2977, 3015, 3061, 3096, 3113, 3125, 3132, 3132]
```

2026-11-08 1,995 → 2026-12-08 3,132（+1,137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `19aa5d04f536` · [字段定义](../../DATASET.md)*
