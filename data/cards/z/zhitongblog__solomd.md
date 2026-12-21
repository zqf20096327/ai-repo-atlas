# zhitongblog/solomd

⭐ 1,975 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zhitongblog/solomd) · [官网](https://solomd.app) · 个人维护 · 中文 README

**本地优先的 Markdown 笔记编辑器，含同步与 AI 功能**

基于 Tauri 2 + Rust + Vue 3 的本地优先 Markdown 编辑器，笔记以纯 .md 文件存储。提供 5 种视图模式（含整篇思维导图）、tldraw/Excalidraw 白板、9 种格式导出、跨 5 平台的 E2EE 同步（WebDAV/iCloud/S3/Git 等）。AI 部分包括：自动发现本地 Ollama/LM Studio 等运行时或 20+ BYOK 云服务商、选区内联改写、多模型 Agent 面板、离线 Rust RAG 搜索，以及内置于 MCP 服务器 solomd-mcp 供 Claude Code/Cursor 等客户端连接。MIT 许可，通过各平台包管理器或安装包分发。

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

- 5 种视图模式：纯所见即所得 / 实时编辑 / 分栏 / 阅读 / 整篇思维导图
- 免费 E2EE 同步覆盖 5 平台，Argon2id + XChaCha20-Poly1305 加密
- 自动发现本地 Ollama/LM Studio/Jan/vLLM/llama.cpp，或 20+ BYOK 云服务商（密钥存系统钥匙串）
- 内置 16 工具 MCP 服务器 solomd-mcp，供 Claude Code/Cursor/Codex 等接入

## 适用场景

- 用本地 .md 文件管理个人知识库与笔记
- 在多设备间加密同步笔记仓库
- 通过 AI 客户端直接读写本地笔记库（MCP）
- 将笔记导出为 PDF/Word/HTML 等格式

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L39:  SoloMD — calm local-first Markdown editor with live WYSIWYG, minimap, file tree, and AI workspace
> L89:  Local-first AI + bundled 16-tool MCP server. Auto-discover local Ollama / LM Studio / Jan / vLLM / llama.cpp (OPR)

## 星数曲线

```mermaid
xychart-beta
    title "zhitongblog/solomd 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1666 --> 2003
    line [1694, 1704, 1719, 1735, 1752, 1762, 1769, 1780, 1787, 1812, 1821, 1833, 1843, 1852, 1872, 1890, 1907, 1914, 1919, 1931, 1945, 1947, 1963, 1967, 1971, 1975]
```

2026-11-22 1,694 → 2026-12-21 1,975（+281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2706dc73e98f` · [字段定义](../../DATASET.md)*
