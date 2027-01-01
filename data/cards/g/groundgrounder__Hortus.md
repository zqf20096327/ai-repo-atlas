# groundgrounder/Hortus

⭐ 46 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/groundgrounder/Hortus) · [官网](https://groundgrounder.github.io/Hortus/) · 个人维护 · 中文 README

**离线原生 Markdown 笔记应用，内置 AI Agent 面板**

面向 macOS、Linux（GTK4）和 Android 的离线 Markdown 工作区，直接读写本地 Markdown 文件夹，三个客户端共享一个 Rust 核心，无 WebView。提供阅读视图、实时预览、双向链接/反向链接/全文检索、22 种 Mermaid 图的 Rust 原生排版与 SVG/PNG/PDF 导出。AI 部分包括支持 OpenAI-compatible 与 Anthropic 协议的内置 Agent 面板（13 个文件夹级工具）、消息前全文件夹快照与按块/文件/会话回滚，以及离线只读的 hortus CLI 与 stdio MCP 服务。许可为 AGPL-3.0-only。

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

- 无 WebView 的原生客户端：macOS AppKit+SwiftUI、Linux GTK4、Android Jetpack Compose 共享 Rust 核心
- Rust 原生排版 22 种 Mermaid 图，可导出 SVG/2× PNG/矢量 PDF
- 内置 Agent 面板支持 OpenAI-compatible 与 Anthropic 协议，消息前自动全文件夹快照并可回滚
- [[wikilinks]]、反向链接、标签、Quick Open 与全文检索连接笔记

## 适用场景

- 本地优先地管理个人 Markdown 知识库并支持双链与反链
- 在笔记中编写并预览 Mermaid 图表后导出交付
- 让内置 Agent 在文件夹范围内执行工具并随时恢复快照

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: Hortus is an offline native Markdown app for **macOS 26.0+**, **Linux (GTK4)**, and **Android** that reads and write
> L76: - **Agent panel**: macOS, Linux, and Android include a built-in direct API Agent with OpenAI-compatible and Anthrop

## 星数曲线

```mermaid
xychart-beta
    title "groundgrounder/Hortus 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 49
    line [9, 12, 15, 16, 17, 16, 19, 21, 22, 23, 26, 35, 44, 46]
```

2026-12-02 9 → 2027-01-01 46（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b700c6d9c692` · [字段定义](../../DATASET.md)*
