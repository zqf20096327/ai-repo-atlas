# groundgrounder/Hortus

⭐ 23 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/groundgrounder/Hortus) · [官网](https://groundgrounder.github.io/Hortus/) · 个人维护

**离线原生 Markdown 笔记应用，含内置 Agent 面板**

跨平台原生 Markdown 应用，覆盖 macOS（AppKit+SwiftUI）、Linux（GTK4/libadwaita）与 Android，三端共享一个 Rust 核心，渲染阅读、编辑与 22 种 Mermaid 图表，不依赖 WebView。笔记功能包括 wikilinks/嵌入/反链/标签、全文检索、Live Preview、多分屏与独立单文件窗口。Agent 面板可调用本地 CLI（ACP/Codex 协议）或直连 OpenAI/Anthropic 协议 API，执行 13 个文件夹级只读工具，发送前自动创建全文件夹快照以支持按块/文件/会话恢复。许可证为 AGPL-3.0-only。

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

- 三端共享 Rust 核心，原生渲染 22 种 Mermaid 图表，无 WebView
- 内置 Agent 面板：本地 CLI（ACP/Codex）或直连 API，13 个只读工具
- Agent 首条消息前自动创建 copy-on-write 全文件夹快照并支持恢复
- 支持 wikilinks、嵌入、反链、标签、全文搜索与源码锚点跳转

## 适用场景

- 本地离线管理个人知识库并绘制 Mermaid 图表
- 在笔记应用侧栏内运行本地 AI CLI 或 API Agent 处理笔记
- Android 上以无 INTERNET 权限的方式查看和编辑同步文件夹中的笔记

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L27: Hortus is an offline Markdown app for **macOS 26.0+**, **Linux (GTK4)**, and **Android**. All three clients share o
> L63: - **Agent panel**: Press `⌘⇧A` / `Ctrl+Shift+A` to run a locally installed CLI from 13 built-in presets over ACP or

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1389eba9ecdb` · [字段定义](../../DATASET.md)*
