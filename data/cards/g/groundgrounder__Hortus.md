# groundgrounder/Hortus

⭐ 22 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/groundgrounder/Hortus) · [官网](https://groundgrounder.github.io/Hortus/) · 个人维护 · 中文 README

**离线原生 Markdown 笔记应用，Rust 内核无 WebView**

跨 macOS、Linux 与 Android 的离线 Markdown 应用，三个端共享一个 Rust 内核，不含 WebView。阅读视图支持标题、表格、LaTeX 公式、代码块渲染，编辑采用 Live Preview 模式；支持打开 Obsidian 文件夹（忽略 .obsidian）或单文件编辑，内建知识图谱、反链、标签、全文搜索。AI 部分：桌面端提供原生 Agent 面板，通过标准 ACP 启动本地已安装的 CLI 或 Codex，发送首条消息前自动快照文件夹并连接只读 hortus MCP 服务器，会话记录以 0600 权限存于本地。提供 DMG、DEB、RPM、Nix、APK 安装包。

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

- 一个 Rust 内核支撑三端阅读、编辑与 22 种 Mermaid 图原生排版
- 原生 Agent 面板：经 ACP 启动本地 CLI 或 Codex，流式回复为原生 Markdown/LaTeX/Mermaid
- 首条消息前文件夹快照，支持按块、文件或会话恢复
- 知识图谱、wikilink 补全、反链与全文搜索

## 适用场景

- 在本地离线管理 Markdown 笔记与知识库
- 直接打开既有 Obsidian 文件夹而不混入应用状态
- 在笔记应用内与本地 AI CLI 对话并将笔记作为上下文
- 大尺寸 Mermaid 图的原生排版与导出 SVG/PNG/PDF

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L27: Hortus is an offline Markdown app for **macOS 26.0+**, **Linux (GTK4)**, and **Android**. The three apps share one 
> L124: Press `⌘⇧A` on macOS or `Ctrl+Shift+A` on Linux to open the panel in the right sidebar. Hortus launches a locally 
> L128: - Before sending the first message, Hortus snapshots the folder and automatically connects the read-only `hortus` 

## 星数曲线

```mermaid
xychart-beta
    title "groundgrounder/Hortus 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 5 --> 23
    line [6, 7, 8, 9, 12, 15, 16, 17, 16, 19, 21, 22, 22]
```

2026-11-22 6 → 2026-12-21 22（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `664bf3e2c6bb` · [字段定义](../../DATASET.md)*
