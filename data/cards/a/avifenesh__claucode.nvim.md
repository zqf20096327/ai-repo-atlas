# avifenesh/claucode.nvim

⭐ 25 · Lua · MIT · 推送 2026-10-31 · [GitHub](https://github.com/avifenesh/claucode.nvim) · 个人维护

**Neovim 桥接插件：在编辑器内调用 Claude Code CLI**

轻量 Neovim 插件，将 Claude Code CLI 接入编辑器工作流：发送提示词、携带文件/选区上下文、弹出窗口流式显示回复、终端分屏运行 CLI、外部修改自动重载缓冲区。核心机制是内置 MCP 服务器，将 Claude 的文件编辑请求转为侧边 diff 预览，用户逐项接受或拒绝后才落盘；支持多实例会话隔离、CLAUDE.md 自动写入指令、运行时切换自动接受模式。前置要求 Neovim 0.10+ 与已安装的 Claude Code CLI 及 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 驱动的 side-by-side diff 预览，接受/拒绝后才修改文件
- 多实例隔离 MCP 服务器，按项目目录哈希区分会话
- 预置 explain/fix/test/complete 等快捷键命令与流式弹窗
- 运行时 :ClaudeAutoAccept 切换免审查自动应用

## 适用场景

- 在 Neovim 内向 Claude 提问和解释代码而不切换窗口
- 审查 Claude 对文件的每处修改后再应用
- 团队通过提交 CLAUDE.md 统一 diff 预览行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: A lightweight Neovim plugin that bridges your editor with Claude Code CLI, bringing AI assistance directly into your
> L85: This plugin includes an MCP (Model Context Protocol) server that provides seamless diff preview functionality. When
> L251: - 🤖 An AI implementation (Claude handles that)

## 星数曲线

```mermaid
xychart-beta
    title "avifenesh/claucode.nvim 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-20 25 → 2026-12-19 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9239cb7c8724` · [字段定义](../../DATASET.md)*
