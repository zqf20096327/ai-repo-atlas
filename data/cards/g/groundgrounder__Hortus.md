# groundgrounder/Hortus

⭐ 23 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/groundgrounder/Hortus) · [官网](https://groundgrounder.github.io/Hortus/) · 个人维护

**跨平台离线原生 Markdown 笔记应用，内置 API Agent**

以 Rust 为核心的离线 Markdown 应用，客户端覆盖 macOS（AppKit/SwiftUI）、Linux（GTK4）与 Android（Jetpack Compose），全部不依赖 WebView。提供就地 Live Preview、22 种 Mermaid 图的 Rust 原生排版、wikilinks/反向链接/全文搜索等链接导航。AI 相关功能为可选项：内置直连 API Agent（OpenAI 兼容与 Anthropic 协议、7 个 provider 预设、13 个文件夹工具），发消息前创建全文件夹快照以便按文件或会话恢复；桌面端还可调用本地安装的 CLI Agent 并提供 stdio MCP 只读工具。安装包含 DMG、DEB/RPM/tar、Nix 与 Android APK。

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

- 三端共享一个 Rust 核心，无 WebView 的原生 Markdown 编辑与 Live Preview
- 22 种 Mermaid 图表在 Rust 中排版，支持 SVG/2×PNG/矢量 PDF 导出
- 内置直连 API Agent：OpenAI 兼容与 Anthropic 协议、13 个文件夹作用域工具、发送前全文件夹快照可恢复
- 桌面端内置终端、本地 CLI Agent（13 个预设，经 ACP/Codex）与只读 hortus mcp

## 适用场景

- 在 macOS/Linux/Android 上离线管理本地 Markdown 知识库
- 在笔记中直接渲染和导出 Mermaid 图表与 LaTeX 数学
- 通过内置 Agent 面板对笔记文件夹做只读问答与变更恢复
- 用 wikilinks、反向链接与全文检索组织个人笔记

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L27: Hortus is an offline Markdown app for **macOS 26.0+**, **Linux (GTK4)**, and **Android**. All three clients share o
> L67: - **Agent panel**: Available on macOS, Linux, and Android, the native panel includes a built-in direct API Agent (O

## 星数曲线

```mermaid
xychart-beta
    title "groundgrounder/Hortus 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 24
    line [8, 9, 12, 15, 16, 17, 16, 19, 21, 22, 23, 23]
```

2026-11-27 8 → 2026-12-26 23（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2bc8d040a543` · [字段定义](../../DATASET.md)*
