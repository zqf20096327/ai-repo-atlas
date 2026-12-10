# codersauce/red

⭐ 306 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 个人维护

**面向 Vim 用户的终端模态编辑器，内置编辑器感知的编码 agent**

用 Rust 编写的终端模态编辑器，单二进制自带默认配置、主题与插件。保留 Vim 模式、动作与操作符，同时提供可选 Helix 编辑模型，集成 Tree-sitter 高亮与 LSP（含第一方 Husk 语言服务器）、原生 Git 工作区、模糊文件查找、Lua 5.5 插件运行时与可分离会话。Agent 面板默认接入 Codex CLI，也可切换 Claude Code：agent 通过编辑器事务读写缓冲与保存文件，行内辅助针对选中代码做审查/解释/重构，编辑保持未保存且可撤销。提供 Homebrew/Nix/Scoop/安装脚本/DEB/RPM 等多种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Vim 兼容模式与可选 Helix 编辑模型（默认关闭）
- Agent 面板接入 Codex 或 Claude Code，编辑经编辑器事务落盘
- Tree-sitter 高亮与内置 LSP 默认项（Rust/TS/JSON/Lua 等）
- 内嵌 Lua 5.5 插件运行时与跨终端/SSH 断连的可分离会话

## 适用场景

- 在终端里用 Vim 键位编辑并获得 LSP 与 Git 工作区
- 让编码 agent 基于未保存缓冲与诊断内容代为修改代码
- SSH 远程开发时断线后恢复编辑会话与运行中的 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: > The Vim-style terminal editor where your coding agent works through your editor.
> L14: configuration. The optional Agent pane can use Codex or Claude Code.
> L148: - **Give your agent the real editor.** Your agent sees open buffers, unsaved changes,

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 287 --> 307
    line [288, 289, 290, 289, 290, 291, 290, 291, 292, 300, 305, 306]
```

2026-11-11 288 → 2026-12-10 306（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1deaf6a03ed8` · [字段定义](../../DATASET.md)*
