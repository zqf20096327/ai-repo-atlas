# codersauce/red

⭐ 309 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 组织维护

**给 Vim 用户的终端模态编辑器：让编码 Agent 在编辑器内工作**

用 Rust 编写的单文件终端编辑器，提供 Vim 模态编辑（兼容 motions、operators、text objects、splits），内置可选的 Helix 编辑模型、Tree-sitter 高亮、LSP 支持、Git 工作区、Lua 插件运行时与会话恢复。Agent 面板可接入 Codex 或 Claude Code CLI，Agent 能读取打开的缓冲区、未保存修改、诊断与选区，其编辑经由编辑器事务保存；另有针对选区/函数的内联审查、解释与重构功能，内联编辑以未保存、可撤销的事务形式呈现。开箱即用，无需配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 读取打开缓冲区、未保存修改与诊断，编辑经编辑器事务保存
- 内联辅助（Space i）针对选区或所在函数生成未保存、可撤销的编辑事务
- 内置 Tree-sitter、LSP 默认项、Git 工作区、Lua 5.5 插件运行时的自包含二进制
- 支持 Vim 与 Helix 两种编辑模型，macOS/Linux 支持可分离会话

## 适用场景

- 在终端里用 Vim 键位写代码并让 Agent 直接在编辑器内修改
- 对选中代码或所在函数做审查、解释与重构
- 在同一终端工作流内完成文件搜索、语言服务器与 Git 操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: > The Vim-style terminal editor where your coding agent works through your editor.
> L13: modern code intelligence in one self-contained Rust binary. Red works without
> L14: configuration. The optional Agent pane can use Codex or Claude Code.

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 13 点)"
    x-axis ["2026-11-14", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 287 --> 311
    line [289, 290, 289, 290, 291, 290, 291, 292, 300, 305, 306, 307, 309]
```

2026-11-14 289 → 2026-12-13 309（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a47f288873b7` · [字段定义](../../DATASET.md)*
