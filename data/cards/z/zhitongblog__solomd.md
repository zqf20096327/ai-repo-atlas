# zhitongblog/solomd

⭐ 2,015 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zhitongblog/solomd) · [官网](https://solomd.app) · 个人维护 · 中文 README

**本地优先 Markdown 笔记编辑器，带 E2EE 同步与本地 AI/MCP**

基于 Tauri 2 + Rust + Vue 3 的 Markdown 笔记编辑器，笔记以纯 .md 文件保存在本地。提供 5 种视图模式（含全笔记思维导图）、内嵌 tldraw/Excalidraw 白板、9 格式导出，以及跨 5 平台的端到端加密同步（WebDAV、iCloud、S3、Git 等后端）。AI 部分：自动发现本地 Ollama/LM Studio/Jan/vLLM/llama.cpp 或 20+ BYOK 云服务商，提供选区改写、多模型 Agent 面板、离线 Rust RAG 搜索，并内置 16 工具 MCP 服务器供 Claude Code/Cursor 等客户端连接。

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

- 5 视图模式含全笔记思维导图与同步分栏
- 5 平台 E2EE 同步（Argon2id + XChaCha20-Poly1305），支持 WebDAV/S3/Git 等后端
- 零配置发现本地 Ollama/LM Studio/vLLM/llama.cpp，20+ BYOK 云服务商，密钥存 OS 钥匙串
- 内置 16 工具 MCP 服务器（solomd-mcp）与 CLI

## 适用场景

- 用 WYSIWYG 方式写 Markdown 笔记并跨设备加密同步
- 在笔记内用本地模型做选区改写与语义搜索
- 让 Claude Code/Cursor 等 AI 客户端通过 MCP 读取本地知识库

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L40:  SoloMD — calm local-first Markdown editor with live WYSIWYG, minimap, file tree, and AI workspace
> L90:  Local-first AI + bundled 16-tool MCP server. Auto-discover local Ollama / LM Studio / Jan / vLLM / llama.cpp (OPR)
> L44:  Native Tauri 2 + Rust + Vue 3 + CodeMirror 6. Zero Electron, zero accounts, zero subscriptions — your notes stay p

## 星数曲线

```mermaid
xychart-beta
    title "zhitongblog/solomd 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1692 --> 2023
    line [1719, 1735, 1752, 1762, 1769, 1780, 1787, 1812, 1821, 1833, 1843, 1852, 1872, 1890, 1907, 1914, 1919, 1931, 1945, 1947, 1963, 1967, 1971, 1975, 1980, 1987, 1996]
```

2026-11-25 1,719 → 2026-12-24 1,996（+277）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e2af050b0423` · [字段定义](../../DATASET.md)*
