# nickjvandyke/opencode.nvim

⭐ 3,955 · Lua · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nickjvandyke/opencode.nvim) · 个人维护

**Neovim 插件：在编辑器中向 OpenCode 发送上下文并回读编辑**

连接 Neovim 与 OpenCode TUI 的桥接插件：通过 operator/按键将当前文件或行区间以 mention 形式送入 OpenCode 提示词，OpenCode 完成编辑后未修改缓冲区自动重载，编辑 hunk 汇入 quickfix 列表供跳转与 diff 审查；支持按 turn 浏览历史 quickfix、statusline 显示连接与会话状态、将 OpenCode 的 SSE 事件转发为 autocmd。定位为补充而非复制 OpenCode 的输入与 diff 界面。要求 Neovim 0.12+、opencode v2+ 和 curl。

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

- operator/mention 将文件与行区间从 Neovim 送入 OpenCode 提示词
- 编辑结果以 quickfix hunk 呈现，支持按 turn 浏览历史
- OpenCode SSE 事件转发为 OpencodeEvent autocmd
- statusline 返回连接与会话状态

## 适用场景

- 在 Neovim 中标记代码位置让 OpenCode agent 编辑
- 用 quickfix 和自家 diff 插件逐 hunk 审查 agent 修改
- 基于 OpenCode 事件在编辑器内自定义自动化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Neovim plugin that bridges Neovim and OpenCode with standard editor primitives.
> L7: Many developers now spend most of their time in agentic CLIs like OpenCode, turning to Neovim to explore code, pinpo

## 星数曲线

```mermaid
xychart-beta
    title "nickjvandyke/opencode.nvim 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3922 --> 3959
    line [3925, 3927, 3926, 3928, 3934, 3936, 3938, 3939, 3941, 3942, 3943, 3944, 3945, 3950, 3952, 3954, 3956, 3953, 3954, 3955, 3955]
```

2026-11-29 3,925 → 2026-12-28 3,955（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fdad28f3c1b7` · [字段定义](../../DATASET.md)*
