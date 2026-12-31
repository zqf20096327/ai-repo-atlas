# zhitongblog/solomd

⭐ 2,069 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zhitongblog/solomd) · [官网](https://solomd.app) · 个人维护 · 中文 README

**本地优先的 Markdown 笔记编辑器，含 AI 重写与 MCP 服务器**

基于 Tauri 2 + Rust + Vue 3 的开源 Markdown 编辑器，笔记以纯 .md 文件存储。核心功能：五种视图模式（含整篇笔记思维导图）、五平台 E2EE 同步（iCloud/WebDAV/网盘/Git 等后端）、tldraw 与 Excalidraw 白板、9 格式导出。AI 部分包括：选区锚定改写、多模型 Agent 面板、离线 Rust RAG 搜索，以及内置 16 工具的 solomd-mcp 服务器供 Claude Code/Cursor 等 AI 客户端读写本地笔记库。支持 Windows/macOS/Linux/iOS/Android 安装包，也可从源码构建。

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

- 五种视图模式，含无损整篇笔记思维导图
- 五平台免费 E2EE 同步，Argon2id + XChaCha20-Poly1305 加密
- 自动发现本地 Ollama/LM Studio/Jan/vLLM/llama.cpp，支持 20+ BYOK 云端提供商
- 内置 16 工具 MCP 服务器（solomd-mcp）与离线 RAG 搜索

## 适用场景

- 在本地以所见即所得方式编写和管理 Markdown 笔记
- 在多设备间端到端加密同步笔记库
- 让 Claude Code/Cursor 等 AI 客户端通过 MCP 读写本地笔记
- 选中文本后用本地或云端模型改写内容

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L67:  Native Tauri 2 + Rust + Vue 3 + CodeMirror 6. Zero Electron, zero accounts, zero subscriptions — your notes stay p
> L119:  Local-first AI + bundled 16-tool MCP server. Auto-discover local Ollama / LM Studio / Jan / vLLM / llama.cpp (OPR

## 星数曲线

```mermaid
xychart-beta
    title "zhitongblog/solomd 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1759 --> 2097
    line [1787, 1812, 1821, 1833, 1843, 1852, 1872, 1890, 1907, 1914, 1919, 1931, 1945, 1947, 1963, 1967, 1971, 1975, 1980, 1987, 1996, 2015, 2029, 2031, 2037, 2057, 2069]
```

2026-12-02 1,787 → 2026-12-31 2,069（+282）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d61a8ceb200e` · [字段定义](../../DATASET.md)*
