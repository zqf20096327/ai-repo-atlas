# yukimemi/omp-term.nvim

⭐ 3 · Lua · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yukimemi/omp-term.nvim) · 个人维护

**在 Neovim 终端缓冲区中运行 omp 编码代理的插件**

纯 Lua 编写的 Neovim 插件，在终端缓冲区内原样运行 omp TUI，同时提供一个 Vim prompt buffer 用于撰写和编辑提示词（多行括号粘贴、图片粘贴引用、ghost 文本抓取）。提供命令管理多个控制台、跨项目会话侧边栏、持久后台会话（关闭编辑器后 omp 继续运行）以及通过 collab relay 加入正在运行的会话。要求 Neovim 0.11+ 且 omp 在 PATH 上，通过 rvpm 或 lazy.nvim 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在真实 Neovim 缓冲区撰写提示词，支持多行括号粘贴与图片引用
- 会话侧边栏与跨项目历史，本地读取 omp 会话文件
- persistent 模式：关闭编辑器后 omp 仍在后台运行，可 detach/reattach
- :OmpAttach 通过端到端加密 relay 加入运行中的 omp 会话

## 适用场景

- 在 Neovim 中以原生编辑体验与 omp 编码代理交互
- 同时管理多个项目的代理控制台与会话
- 关闭编辑器后让代理任务继续在后台运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Run omp in a Neovim terminal buffer and write your prompts in a real Neovim buffer. Pure Lua: no
> L21: - Neovim >= 0.11
> L22: - `omp` on `PATH` (on Windows `omp.exe` is preferred over the `omp.cmd` wrapper; set `exe` to override)

## 星数曲线

```mermaid
xychart-beta
    title "yukimemi/omp-term.nvim 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a41208099fd1` · [字段定义](../../DATASET.md)*
