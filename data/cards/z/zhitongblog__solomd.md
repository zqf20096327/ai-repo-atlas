# zhitongblog/solomd

⭐ 1,780 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/zhitongblog/solomd) · [官网](https://solomd.app) · 个人维护 · 中文 README

**本地优先的 Markdown 编辑器，内置本地 AI 与 MCP 服务器**

基于 Tauri 2 + Vue 3 + Rust 的跨平台 Markdown 笔记应用，覆盖 macOS/Windows/Linux/iOS/Android 五平台。核心为纯所见即所得/实时预览/分屏三种编辑模式、[[Wikilinks]] 双链库、9 种格式导出（无需 Pandoc）、按 workspace 绑定云盘或 Git 的端到端加密同步、libgit2 内置的 AutoGit 快照。AI 部分包括行内改写、Agent 面板笔记对话、设备端 Rust 嵌入器的离线语义 RAG 搜索、OPR 本地模型自动发现与 20+ BYOK 云端 provider，并捆绑 16 工具的 solomd-mcp 服务器供 AI 客户端驱动笔记库。MIT 许可，无账号与托管服务器。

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

- 三种编辑模式与 9 格式内置导出（PDF/DOCX/EPUB/LaTeX 等，免 Pandoc）
- 捆绑 solomd-mcp 服务器：16 个工具，支持多 vault 联合与 stdio/HTTP 传输
- OPR 一键发现本地 Ollama/LM Studio/Jan/vLLM/llama.cpp，20+ BYOK provider 密钥存 OS keychain
- 100% 离线的设备端语义 RAG 搜索与 AutoGit 版本快照

## 适用场景

- 在本地文件夹中写作、双链组织笔记并多平台加密同步
- 通过 Claude Desktop/Cursor 等 AI 客户端读写和检索自己的笔记库
- 离线环境下对笔记做语义搜索与 AI 改写翻译
- 一条命令把周记汇总为周报并自动提交 git 快照

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L33: Your notes live in a plain folder. **SoloMD gives you Typora’s quiet, centered writing feel, Obsidian’s local-first
> L49: 2. **Connected local vault across 5 platforms.** Native apps for **macOS, Windows (x64 + ARM64), Linux (x64 + ARM64
> L50: 3. **Local AI & MCP endpoint.** Inline AI rewrite (`⌘J`), right-side Agent Panel (streamed chat-with-vault, `[[wiki

## 星数曲线

```mermaid
xychart-beta
    title "zhitongblog/solomd 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1317 --> 1822
    line [1395, 1411, 1429, 1448, 1457, 1465, 1359, 1526, 1544, 1561, 1576, 1596, 1609, 1622, 1634, 1652, 1657, 1669, 1683, 1694, 1704, 1719, 1735, 1752, 1762, 1769, 1780]
```

2026-10-28 1,395 → 2026-11-30 1,780（+385）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `edd0690009d9` · [字段定义](../../DATASET.md)*
