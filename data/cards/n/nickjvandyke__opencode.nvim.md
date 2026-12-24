# nickjvandyke/opencode.nvim

⭐ 3,956 · Lua · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nickjvandyke/opencode.nvim) · 个人维护

**Neovim 插件：将 OpenCode 终端代理接入编辑器工作流**

连接 Neovim 与 OpenCode 的插件：通过 mention 操作把 Neovim 中的文件/行范围送入 OpenCode 提示词；OpenCode 编辑文件后未修改缓冲区自动重载，并为每轮可审查的编辑生成带时间戳的 quickfix 列表，供用户用 diff 插件逐 hunk 审查。另提供 statusline 会话状态展示与 OpenCode Server-Sent-Events 转发为 autocmd。依赖 Neovim 0.12+、opencode v2+ 与 curl。本体不复制 OpenCode 的输入框或 diff 视图，仅补充编辑器原语。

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

- g o 键位/操作符将文件或行范围 mention 进 OpenCode 提示词
- OpenCode 编辑后未修改缓冲区自动重载（依赖 autoread）
- 每轮编辑生成 quickfix 列表，支持 :colder/:chistory 浏览历史轮次
- OpenCode SSE 事件转发为 OpencodeEvent autocmd，可按类型过滤

## 适用场景

- 在 Neovim 中选定代码位置发给 OpenCode 处理
- 用 quickfix 配合 diff 插件逐条审查 agent 的代码修改
- 在 statusline 中展示 OpenCode 连接与会话状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Neovim plugin that bridges Neovim and OpenCode with standard editor primitives.
> L15: Requires Neovim 0.12+, `opencode` v2+, and `curl`.

## 星数曲线

```mermaid
xychart-beta
    title "nickjvandyke/opencode.nvim 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3920 --> 3959
    line [3924, 3923, 3925, 3927, 3926, 3928, 3934, 3936, 3938, 3939, 3941, 3942, 3943, 3944, 3945, 3950, 3952, 3954, 3956]
```

2026-11-25 3,924 → 2026-12-24 3,956（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b33ee96c3ab9` · [字段定义](../../DATASET.md)*
