# nickjvandyke/opencode.nvim

⭐ 3,955 · Lua · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nickjvandyke/opencode.nvim) · 个人维护

**Neovim 插件：把 OpenCode CLI 接入编辑器工作流**

连接 Neovim 与 OpenCode CLI 的插件：用 operator/motion 将文件或行区间提及（mention）到 OpenCode 提示词，OpenCode 完成编辑后，未修改缓冲区自动重载，编辑差异以标准 quickfix 列表逐 hunk 呈现供审查，并支持 statusline 状态展示与 Server-Sent-Events 转发为 Neovim autocmd。要求 Neovim 0.12+、OpenCode v2+ 与 curl；不复制 OpenCode 的输入框或 diff 视图，而是复用 Neovim 原生原语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- go operator/motion 将行级位置发送到 OpenCode 提示词
- 编辑结果落入标准 quickfix 列表，支持 :colder/:chistory 浏览历史回合
- OpenCode SSE 事件转发为 OpencodeEvent autocmd
- 同一项目下 Neovim 与 OpenCode TUI 自动连接（10 秒内）

## 适用场景

- 在 Neovim 中精确指派代码位置给 OpenCode agent 处理
- 审查 OpenCode 的每轮编辑并通过 diff 插件检查改动
- 在 statusline 显示 OpenCode 连接与会话状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Neovim plugin that bridges Neovim and OpenCode with standard editor primitives.
> L7: Many developers now spend most of their time in agentic CLIs like OpenCode, turning to Neovim to explore code, pinpo
> L15: Requires Neovim 0.12+, `opencode` v2+, and `curl`.

## 星数曲线

```mermaid
xychart-beta
    title "nickjvandyke/opencode.nvim 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 3923 --> 3959
    line [3927, 3926, 3928, 3934, 3936, 3938, 3939, 3941, 3942, 3943, 3944, 3945, 3950, 3952, 3954, 3956, 3953, 3954, 3955, 3955]
```

2026-12-01 3,927 → 2026-12-30 3,955（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `41542468a30d` · [字段定义](../../DATASET.md)*
