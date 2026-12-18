# jayli/vim-easycomplete

⭐ 434 · Vim Script · MIT · 推送 2026-12-11 · [GitHub](https://github.com/jayli/vim-easycomplete) · [官网](https://github.com/jayli/vim-easycomplete/wiki) · 个人维护 · 中文 README

**给 Vim/Neovim 用户的开箱即用代码补全插件，集成 LSP 与 Tabnine**

面向 vim/nvim 的补全插件，宣称 Linux/macOS 上开箱即用，vim 侧以 vimscript 实现保证兼容性、nvim 侧以 lua 实现并带 Rust 性能模式。提供完整 LSP 支持、一键安装各语言 LSP Server（`:InstallLspServer`，也可经 mason.nvim）、路径/关键字/片段/cmdline 补全、诊断跳转与定义跳转等。AI 部分为集成的 Tabnine 补全与行内建议（默认开启，可配置关闭），也可搭配 copilot.nvim。各语言 LSP Server 与片段引擎（ultisnips/LuaSnip）需按需另装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整 LSP 支持，一条命令安装对应语言服务器
- 集成 Tabnine 的 AI 补全与行内建议（nvim）
- 支持路径、关键字、snippet 与 cmdline 补全，含诊断/定义跳转命令集
- Rust 实现的性能模式（macOS x86）与 nvim lua 路径

## 适用场景

- 在 Vim/Neovim 里一站式配置多语言代码补全与诊断
- 用 Tabnine 在编辑器内获得 AI 行内代码建议
- 希望通过 mason.nvim 统一管理 LSP 服务器

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: Vim-easycomplete is a fast and minimalism style completion plugin for vim/nvim. It aims to be available out of the 
> L21: - AI coding assistant via tabnine.
> L275: Vim-easycomplete integrates Tabnine already. Install TabNine: `:InstallLspServer tabnine`.

## 星数曲线

```mermaid
xychart-beta
    title "jayli/vim-easycomplete 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-18"]
    y-axis "stars" 433 --> 436
    line [435, 434, 434]
```

2026-11-19 435 → 2026-12-18 434（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `e64d2403d234` · [字段定义](../../DATASET.md)*
