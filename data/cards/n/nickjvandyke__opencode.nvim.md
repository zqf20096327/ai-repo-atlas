# nickjvandyke/opencode.nvim

⭐ 3,955 · Lua · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nickjvandyke/opencode.nvim) · 个人维护

**Neovim 插件：在编辑器中向 OpenCode 发送位置并回收编辑**

桥接 Neovim 与 OpenCode 的插件：通过 mention 操作把 Neovim 中的文件/行位置发送到 OpenCode 提示词，OpenCode 编辑文件后未修改缓冲区自动重载，可审阅的编辑以 quickfix 列表呈现（每 hunk 一条，支持 :colder/:cnewer 浏览历史轮次）；还提供 statusline 连接/会话状态接口，并将 OpenCode 的 Server-Sent-Events 转发为 Neovim autocmd。定位为补充 OpenCode TUI 而非在编辑器内复制其输入/命令/diff 视图。要求 Neovim 0.12+、opencode v2+ 与 curl。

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

- g o {motion} 等 keymap 将文件/行范围 mention 到 OpenCode 提示词
- OpenCode 编辑后未修改缓冲区自动重载（依赖 autoread）
- 每轮编辑生成 quickfix 列表并支持历史轮次导航
- OpenCode SSE 事件转发为 OpencodeEvent autocmd，可按事件类型过滤

## 适用场景

- 在 Neovim 中精确定位代码位置交给 OpenCode agent 处理
- 用 quickfix 与自带 diff 插件审阅 OpenCode 的编辑
- 在 statusline 展示 OpenCode 连接与会话状态
- 基于 autocmd 编写自定义的事件响应脚本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Neovim plugin that bridges Neovim and OpenCode with standard editor primitives.
> L7: Many developers now spend most of their time in agentic CLIs like OpenCode, turning to Neovim to explore code, pinpo

## 星数曲线

```mermaid
xychart-beta
    title "nickjvandyke/opencode.nvim 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3920 --> 3959
    line [3923, 3925, 3927, 3926, 3928, 3934, 3936, 3938, 3939, 3941, 3942, 3943, 3944, 3945, 3950, 3952, 3954, 3956, 3953, 3954, 3955]
```

2026-11-28 3,923 → 2026-12-27 3,955（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9cf1155e3cb8` · [字段定义](../../DATASET.md)*
