# sweetrb/apple-notes-mcp

⭐ 219 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sweetrb/apple-notes-mcp) · 个人维护

**让 AI 助手读写整理 macOS Apple Notes 的 MCP 服务器**

本地运行的 MCP 服务器，通过 AppleScript、签名的 Apple Shortcuts 和只读数据库访问操作 macOS 上的 Apple Notes：创建/搜索/编辑笔记，管理文件夹、账户、原生标签、清单、表格、置顶与附件，并支持导出 Markdown/HTML/JSON、读取音频转录与绘画、运行查询语言。通过 stdio 供 Claude Code、Claude Desktop、Codex、Hermes、Antigravity、Gemini Spark 等 MCP 客户端注册使用，依赖 Node.js 20+ 及 macOS 自动化权限、完全磁盘访问等系统授权，仅支持 macOS。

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

- MCP stdio 服务器，支持 Claude Code/Desktop、Codex、Hermes、Antigravity、Gemini Spark 等客户端注册
- 通过 AppleScript、Apple Shortcuts 与只读数据库访问操作 Notes，全部本地运行
- 管理标签、清单、表格、置顶、链接、附件，导出 Markdown/HTML/JSON
- get-capabilities 报告当前 macOS 版本的功能可用性

## 适用场景

- 让 AI 把对话内容保存为 Apple Notes 笔记
- 用自然语言搜索和读取个人笔记库
- 批量整理笔记到不同文件夹
- 将笔记导出为 Markdown/HTML/JSON

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that lets Claude (Claude Code and Claude Desktop), Codex, and other MCP client
> L30: The AI assistant communicates with this server, which then uses AppleScript to interact with the Notes app on your 
> L46: - A client that can launch a local stdio MCP server on this Mac. The configurations below cover Claude Code, Claude

## 星数曲线

```mermaid
xychart-beta
    title "sweetrb/apple-notes-mcp 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 194 --> 222
    line [196, 197, 198, 199, 200, 201, 202, 204, 206, 207, 208, 209, 211, 212, 215, 218, 219, 220, 219, 219]
```

2026-11-18 196 → 2026-12-17 219（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f5a5e0970688` · [字段定义](../../DATASET.md)*
