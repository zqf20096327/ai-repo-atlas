# ailenshen/apple-notes-mcp

⭐ 19 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ailenshen/apple-notes-mcp) · 个人维护 · 中文 README

**让 Claude 读取和编辑 Apple Notes 的 MCP 服务器**

一个运行在 macOS 上的 MCP 服务器，通过 stdio 与 Claude Code、Claude Desktop 或 claude.ai 等客户端连接，使 AI 能够读取、搜索、创建和编辑 Apple Notes。提供 10 个工具，覆盖文件夹概览、全文检索、Markdown 读写、附件查看（图片/扫描/PDF/视频）、笔记移动、文件夹管理与导出为 zip。写入时只改动差异部分以保留原生格式（标题、清单、表格、高亮等），写入前检测冲突并拒绝覆盖、每次修改前自动备份。需要 macOS 26+ 与 Node.js 24+，需授予完全磁盘访问与 Notes 自动化权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 MCP 工具覆盖笔记的搜索、读取、创建、编辑、移动、导出
- 写入仅改动差异部分，保留 Apple Notes 原生格式与 Markdown 无法表达的样式
- 编辑冲突检测：笔记被改动后拒绝写入，修改前自动备份
- 通过 stdio 通信，可经 HTTP 桥接供 claude.ai 远程使用

## 适用场景

- 用自然语言让 AI 查询、整理和归档我的 Apple Notes
- 让 AI 在会议笔记里追加内容或勾选购物清单
- 把整个文件夹的笔记连同附件导出备份到磁盘
- 让 AI 描述笔记里的图片和收据扫描件

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: apple-notes-mcp MCP server
> L13: **Requires:** macOS 26 (Tahoe) or later, Node.js 24+, and Claude Code, Claude Desktop (including Cowork and Code se
> L93: The server talks over stdio. To use it from claude.ai, put it behind a bridge that forwards HTTP requests to stdio,

## 星数曲线

```mermaid
xychart-beta
    title "ailenshen/apple-notes-mcp 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-24", "2026-12-27"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-28 17 → 2026-12-27 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c1a28ebda49f` · [字段定义](../../DATASET.md)*
