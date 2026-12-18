# zhitongblog/solomd

⭐ 1,963 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zhitongblog/solomd) · [官网](https://solomd.app) · 个人维护 · 中文 README

**本地优先 Markdown 笔记编辑器，内置 AI 与 MCP 服务**

基于 Tauri 2 + Vue 3 + Rust 的跨平台 Markdown 编辑器，覆盖 macOS/Windows/Linux/iOS/Android 五端。核心机制：Pure WYSIWYG/Live Preview/Split 三种编辑模式、9 种格式导出（无需 Pandoc）、AutoGit 每次保存快照（内置 libgit2）、AES-256 端到端加密同步，以及离线 Rust 嵌入器驱动的语义 RAG 搜索。AI 部分：OPR 自动发现本地 Ollama/LM Studio/vLLM/llama.cpp，支持 20+ BYOK 云端 provider，密钥存于系统钥匙串；捆绑 solomd-mcp 二进制暴露 17 个工具供 Claude Desktop/Cursor 等客户端操作 vault。README 声明项目几乎完全由 Claude Code 编写与维护，MIT 许可。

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

- 捆绑 solomd-mcp 服务器，17 个工具支持多 vault 联邦
- OPR 一键自动发现本地 Ollama/LM Studio/Jan/vLLM/llama.cpp
- 20+ BYOK 云端 provider，密钥存 OS keychain
- AutoGit 每次保存快照，libgit2 内置无需系统 git

## 适用场景

- 用 Typora 式写作体验管理本地 Markdown 知识库
- 让 Claude Code/Cursor 通过 MCP 直接读写我的笔记
- 在无网络环境下做 vault 内语义搜索与 AI 改写

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L33: Your notes live in a plain folder. **SoloMD gives you Typora’s quiet, centered writing feel, Obsidian’s local-first
> L49: 2. **Connected local vault across 5 platforms.** Native apps for **macOS, Windows (x64 + ARM64), Linux (x64 + ARM64
> L50: 3. **Local AI & MCP endpoint.** Inline AI rewrite (`⌘J`), right-side Agent Panel (streamed chat-with-vault, `[[wiki

## 星数曲线

```mermaid
xychart-beta
    title "zhitongblog/solomd 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1627 --> 1993
    line [1657, 1669, 1683, 1694, 1704, 1719, 1735, 1752, 1762, 1769, 1780, 1787, 1812, 1821, 1833, 1843, 1852, 1872, 1890, 1907, 1914, 1919, 1931, 1945, 1947, 1963]
```

2026-11-19 1,657 → 2026-12-18 1,963（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `f81d11ff53e7` · [字段定义](../../DATASET.md)*
