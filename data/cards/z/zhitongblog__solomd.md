# zhitongblog/solomd

⭐ 1,987 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/zhitongblog/solomd) · [官网](https://solomd.app) · 个人维护 · 中文 README

**5 平台端到端加密同步的本地优先 Markdown 编辑器，带本地 AI 与 MCP 服务器**

基于 Tauri 2 + Rust + Vue 3 + CodeMirror 6 的 Markdown 笔记应用，笔记以纯 .md 文件存于本地磁盘。提供 WYSIWYG/Live Edit/分栏/思维导图等 5 种视图，内嵌 tldraw 与 Excalidraw 白板，支持跨 5 平台的 E2EE 同步（iCloud/WebDAV/网盘/Git 等）与 9 格式导出。AI 部分包括自动发现本地运行时或 BYOK 云端模型的选区改写、多模型 Agent 面板、离线 Rust RAG 搜索，以及附带 16 工具的 solomd-mcp 服务器供外部 AI 客户端连接本地仓库。安装包约 14–30 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 种视图模式，含无损整篇笔记思维导图视图
- Argon2id + XChaCha20-Poly1305 端到端加密的跨 5 平台同步
- 自动发现本地 Ollama / LM Studio / Jan / vLLM / llama.cpp 或 20+ BYOK 云端模型
- 附带 16 工具 MCP 服务器（solomd-mcp）供 Claude Code、Cursor 等客户端接入

## 适用场景

- 在 Windows/macOS/Linux/iOS/Android 间加密同步本地 Markdown 笔记
- 用本地大模型对笔记选区做改写与离线语义搜索
- 把个人知识库通过 MCP 暴露给 AI 客户端查询与编辑
- 将 Markdown 导出为 PDF/Word/HTML 等 9 种格式

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L39:  SoloMD — calm local-first Markdown editor with live WYSIWYG, minimap, file tree, and AI workspace
> L89:  Local-first AI + bundled 16-tool MCP server. Auto-discover local Ollama / LM Studio / Jan / vLLM / llama.cpp (OPR)
> L108: |**Bundled 16-Tool MCP Server**|**✅ Multi-vault federation (`solomd-mcp`)**|❌ (community plugins)|❌|❌|

## 星数曲线

```mermaid
xychart-beta
    title "zhitongblog/solomd 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1676 --> 2015
    line [1704, 1719, 1735, 1752, 1762, 1769, 1780, 1787, 1812, 1821, 1833, 1843, 1852, 1872, 1890, 1907, 1914, 1919, 1931, 1945, 1947, 1963, 1967, 1971, 1975, 1980, 1987]
```

2026-11-24 1,704 → 2026-12-23 1,987（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d09e82bb2ed1` · [字段定义](../../DATASET.md)*
