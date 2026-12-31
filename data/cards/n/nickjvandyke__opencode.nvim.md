# nickjvandyke/opencode.nvim

⭐ 3,957 · Lua · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nickjvandyke/opencode.nvim) · 个人维护

**Neovim 插件：将 OpenCode 会话接入编辑器工作流**

一个 Neovim 插件，通过标准编辑器原语连接 Neovim 与 OpenCode：用 Neovim motion/可视选择把精确位置推送到 OpenCode（mention），OpenCode 完成编辑后自动重载未修改缓冲区，并把每轮编辑以 hunk 为单位写入 Neovim 原生 quickfix 列表，支持 ]q/[q 跳转、:colder/:cnewer 浏览历史轮次，可与既有导航与 diff 插件组合。依赖 Neovim 0.12+、opencode v2+ 与 curl；二者在同一项目内自动连接。另提供 statusline 状态与 OpenCode SSE 事件转发为 autocmd。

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

- 用 motion/可视选择将精确行位置 mention 给 OpenCode
- 编辑结果以标准 quickfix 列表逐 hunk 呈现，支持非阻塞审阅
- OpenCode SSE 事件转发为 OpencodeEvent autocmd，可自定义处理
- 提供 :checkhealth 故障排查与可配置的 quickfix/重载开关

## 适用场景

- 在 Neovim 中审阅 OpenCode agent 产生的每一处编辑
- 不离开现有编辑器环境与配置，与 diff 插件组合使用
- 通过 statusline 展示 OpenCode 连接与会话状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Neovim plugin that bridges Neovim and OpenCode with standard editor primitives. Push exact locations to OpenCode usi
> L9: Requires Neovim 0.12+, `opencode` v2+, and `curl`.
> L93: OpenCode's Server-Sent-Events are forwarded as `OpencodeEvent` autocmds:

## 星数曲线

```mermaid
xychart-beta
    title "nickjvandyke/opencode.nvim 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 3923 --> 3960
    line [3927, 3926, 3928, 3934, 3936, 3938, 3939, 3941, 3942, 3943, 3944, 3945, 3950, 3952, 3954, 3956, 3953, 3954, 3955, 3957]
```

2026-12-02 3,927 → 2026-12-31 3,957（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8794646e75d1` · [字段定义](../../DATASET.md)*
