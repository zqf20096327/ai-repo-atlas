# iairu/notepadex

⭐ 13 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/iairu/notepadex) · [官网](https://www.notepadex.com) · 个人维护

**Rust 编写的开源代码编辑器与 Notepad++ 替代品，跨四平台**

用 Rust 构建的源码编辑器，定位为 Notepad++ 的开源替代品，支持 Windows、macOS、Linux 与浏览器。单窗口内置文件浏览器、draw.io/Excalidraw 图表、实时 Markdown 笔记与关系图视图、大日志查看器，并带语言服务器、git、调试器、终端与数据库工具。AI 功能为可选：本机 Ollama 模型的 agent 面板与补全，以及供 Claude 等助手调用的 MCP 服务器，默认关闭。提供各平台安装包；项目处于早期开发阶段，衍生自 Notepad++ 与 Zed，采用 GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单窗口集成 draw.io、Excalidraw、实时 Markdown 与日志查看器
- 本机 Ollama 模型的 agent 面板与代码补全（默认关闭）
- 内置 MCP 服务器，可供 Claude 等助手调用
- 兼容 Notepad++ 插件、Zed 扩展与 Lua 脚本

## 适用场景

- 替代 Notepad++ 在 Windows/macOS/Linux 上编辑代码
- 在一个窗口里写笔记、画图表并查看大日志文件
- 用本地 Ollama 模型获得补全与 agent 辅助
- 通过 MCP 让 Claude 等助手访问编辑器

## 场景标签

 · 领域:开发工具/编辑器

## 证据(README 行号)

> L48: - **AI on your terms:** an agent panel and completions on your own Ollama models, and an MCP server for Claude and 
> L5:  A fast, native source code editor with familiar menus, dialogs and shortcuts.

## 星数曲线

```mermaid
xychart-beta
    title "iairu/notepadex 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-25 13 → 2026-12-26 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8f9519e93134` · [字段定义](../../DATASET.md)*
