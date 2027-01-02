# iairu/notepadex

⭐ 16 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/iairu/notepadex) · [官网](https://www.notepadex.com) · 个人维护

**开源 Rust 代码编辑器，为 Notepad++ 用户提供跨平台替代**

用 Rust 编写的源码编辑器，覆盖 Windows、macOS、Linux 和浏览器，定位为 Notepad++ 的开源替代（GPL-3.0，派生自 Notepad++ 与 Zed）。内置功能包括 draw.io/Excalidraw 图表编辑、实时渲染 Markdown 笔记与图谱、大日志查看器、语言服务器、git、终端、调试器、数据库与命令面板。AI 方面支持接入用户自己的 Ollama 模型做 agent 面板与补全、内置离线小模型补全，并提供可关闭的 MCP server。README 声明项目处于早期开发阶段，安装包尚未签名。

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

- 支持打开并编辑 .drawio 与 .excalidraw 文件（形状库、页面、图层）
- Markdown 即时渲染与笔记链接图谱视图
- 日志查看器支持大文件级别统计、过滤、跳转与合并
- 接入用户自有 Ollama 模型的 agent 面板与补全，及内置离线小模型补全与 MCP server

## 适用场景

- 在 Windows/macOS/Linux 上寻找 Notepad++ 的跨平台替代编辑器
- 在编辑器内直接查看和过滤大型日志文件
- 用本地 Ollama 模型获得代码补全与 agent 辅助
- 在一个窗口里同时编辑代码、维护 Markdown 笔记和图表

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  A fast, native source code editor with familiar menus, dialogs and shortcuts.
> L57: - **AI on your terms:** an agent panel and completions on your own Ollama models, completions from a small model th
> L121: NotepadEX is free software under the GNU General Public License, version 3 or later. It derives from Notepad++ and

## 星数曲线

```mermaid
xychart-beta
    title "iairu/notepadex 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-25 13 → 2027-01-02 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `654d58c60d66` · [字段定义](../../DATASET.md)*
