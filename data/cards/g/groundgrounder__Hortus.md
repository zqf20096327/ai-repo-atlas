# groundgrounder/Hortus

⭐ 47 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/groundgrounder/Hortus) · [官网](https://groundgrounder.github.io/Hortus/) · 个人维护 · 中文 README

**离线本地 Markdown 工作区，四端原生客户端带 Agent 面板**

以共享 Rust 核心驱动四个原生前端（macOS AppKit+SwiftUI、Linux GTK4+libadwaita、Android Jetpack Compose、终端 ratatui），直接读写本地 Markdown 文件夹，无 WebView。提供阅读/实时预览、双链与反链、全文搜索、22 种 Mermaid 图表的 Rust 原生排版与导出、LaTeX 数学渲染及终端 TUI 工作区。Agent 部分提供直连 API 面板（OpenAI 兼容与 Anthropic 协议、13 个文件夹级工具）和 13 个本地 ACP/Codex CLI 预设，Agent 首条消息前创建全文件夹快照，可按块/文件/会话恢复；`hortus mcp` 子命令提供只读 stdio MCP。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Rust 核心驱动 macOS/Linux/Android/Terminal 四个原生客户端，无 WebView
- 22 种 Mermaid 图表的 Rust 原生分栏排版，可导出 SVG/PNG/PDF
- Agent 面板支持 OpenAI 兼容与 Anthropic 协议及 13 个本地 CLI 预设，带全文件夹快照恢复
- 内置 [[wikilinks]]、反链、标签、Quick Open 与全文搜索

## 适用场景

- 在本地文件夹中离线管理 Markdown 笔记与知识库
- 在笔记应用内直接调用 AI Agent 编辑或查询笔记
- 在终端环境中用 TUI 浏览、编辑和搜索笔记

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L1: Hortus · Native Markdown workspace for macOS, Linux, Android, and Terminal · Visit Website
> L5: Hortus is an offline native Markdown app with four native frontends for **macOS 26.0+** (AppKit + SwiftUI), **Linux*
> L92: - **Agent panel**: macOS, Linux, and Android include a built-in direct API Agent with OpenAI-compatible and Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "groundgrounder/Hortus 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 49
    line [12, 15, 16, 17, 16, 19, 21, 22, 23, 26, 35, 44, 46, 46]
```

2026-12-03 12 → 2027-01-02 46（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `84fb0f1e5f88` · [字段定义](../../DATASET.md)*
