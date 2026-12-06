# codersauce/red

⭐ 292 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/codersauce/red) · [官网](https://rededitor.app) · 组织维护

**终端里的 Vim 风格模态编辑器，编码 agent 在编辑器内工作**

用 Rust 编写的单二进制终端文本编辑器，提供 Vim 式模态编辑（六种模式、motion、operator）、Tree-sitter 语法高亮、LSP 支持、Git 工作区、Lua 插件系统和主题。Agent 集成机制：Agent 面板默认接 Codex CLI，可切换 Claude Code；agent 通过编辑器的修订检查工具读取打开的缓冲区、未保存内容和诊断，并经编辑器事务路径写盘；内联辅助（Space i）用临时只读上下文审查、解释或重构选区。安装零配置，支持 Homebrew/Nix/Scoop/脚本安装与自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 通过编辑器事务读写文件，编辑保存经过 Red 的保存路径
- Agent 面板支持 Codex 或 Claude Code，会话可续接
- 内联辅助生成未保存、可撤销的编辑事务
- Vim 兼容模式 + Tree-sitter + LSP + Git 一体化打包

## 适用场景

- 在终端保持 Vim 操作习惯的同时使用编码 agent
- 让 agent 查看未保存缓冲区与诊断后再修改代码
- SSH 断线后恢复会话继续编辑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: > The Vim-style terminal editor where your coding agent works through your editor.
> L14: configuration. The optional Agent pane can use Codex or Claude Code.

## 星数曲线

```mermaid
xychart-beta
    title "codersauce/red 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-22", "2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-06"]
    y-axis "stars" 233 --> 297
    line [238, 286, 288, 289, 290, 289, 290, 291, 290, 291, 292]
```

2026-11-06 238 → 2026-12-06 292（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0e95f1907d11` · [字段定义](../../DATASET.md)*
