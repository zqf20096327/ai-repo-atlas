# zhitongblog/solomd

⭐ 1,872 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/zhitongblog/solomd) · [官网](https://solomd.app) · 个人维护 · 中文 README

**本地优先的 Markdown 笔记编辑器，内置 MCP 服务器供 AI 客户端驱动笔记库**

基于 Tauri 2 + Vue 3 + Rust 的本地优先 Markdown 编辑器，覆盖 macOS/Windows/Linux/iOS/Android 五平台。核心功能包括三种编辑模式、9 格式导出（无需 Pandoc）、库级加密云/Git 同步、AutoGit 快照、离线语义 RAG 搜索。AI 部分：OPR 自动发现本地 Ollama/LM Studio/vLLM/llama.cpp 服务器，支持 20+ BYOK 云服务商（密钥存 OS 钥匙串），内置 16 工具 MCP 服务器（solomd-mcp）供 Claude Desktop/Cursor/Claude Code 等客户端读写笔记库。MIT 许可，由个人维护者配合 Claude Code 开发。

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

- 内置 16 工具 MCP 服务器，支持多库 federation 与 stdio/HTTP 两种传输
- OPR 一键自动发现本地 Ollama/LM Studio/Jan/vLLM/llama.cpp 服务器
- 100% 离线语义 RAG 搜索（设备端 Rust 嵌入器，无网络调用）
- 9 格式导出零外部依赖，AutoGit 每次保存提交快照

## 适用场景

- 在本地笔记库上直接让 Claude Code/Cursor 等客户端读写和管理笔记
- 在无网络环境下对个人知识库做语义搜索
- 跨五平台同步加密笔记并保留每条笔记的版本历史

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L33: Your notes live in a plain folder. **SoloMD gives you Typora’s quiet, centered writing feel, Obsidian’s local-first
> L50: 3. **Local AI & MCP endpoint.** Inline AI rewrite (`⌘J`), right-side Agent Panel (streamed chat-with-vault, `[[wiki

## 星数曲线

```mermaid
xychart-beta
    title "zhitongblog/solomd 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1494 --> 1884
    line [1526, 1544, 1561, 1576, 1596, 1609, 1622, 1634, 1652, 1657, 1669, 1683, 1694, 1704, 1719, 1735, 1752, 1762, 1769, 1780, 1787, 1812, 1821, 1833, 1843, 1852, 1852]
```

2026-11-08 1,526 → 2026-12-08 1,852（+326）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b3879837fb7d` · [字段定义](../../DATASET.md)*
