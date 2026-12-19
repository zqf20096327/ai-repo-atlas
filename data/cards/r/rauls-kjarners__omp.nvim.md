# rauls-kjarners/omp.nvim

⭐ 28 · Lua · MIT · 推送 2026-12-12 · [GitHub](https://github.com/rauls-kjarners/omp.nvim) · 个人维护

**让 Oh My Pi 编码 agent 实时感知 Neovim 编辑上下文的桥接插件**

omp.nvim 是连接 Neovim 编辑器与 Oh My Pi (OMP) 编码 agent 的集成桥：通过 libuv Unix socket 以非阻塞方式向活跃的 OMP 终端会话广播光标位置、活动文件与可视选区，并将活动文件路径作为隐藏背景附到每条 prompt 上。安装分两步：作为 OMP 扩展（omp plugin install）与 Neovim 插件（lazy.nvim 配置）。要求 Neovim ≥ 0.10.0 且 OMP ≥ 18.11.3，提供 :checkhealth omp 自检命令。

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

- 零配置上下文：agent 自动获知活动文件与精确行号（如 src/main.ts:42）
- 支持可视选区高亮（行范围标注）
- 基于 libuv Unix socket 的非阻塞通信，不影响编辑器性能
- 活动文件路径自动注入 prompt 作为隐藏上下文

## 适用场景

- 在 Neovim 中使用 OMP 编码 agent 时免去手动粘贴文件路径
- 让 agent 精确针对当前光标或选中的代码块工作
- 在 LazyVim 中以侧边面板形式运行 OMP 终端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: A seamless integration bridge between Neovim and the Oh My Pi (OMP) coding agent.
> L8: This plugin allows an active OMP terminal session to perfectly track your cursor, active file, and visual selections
> L20: - Oh My Pi >= 18.11.3

## 星数曲线

```mermaid
xychart-beta
    title "rauls-kjarners/omp.nvim 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-30", "2026-12-19"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-20 26 → 2026-12-19 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1ab5f0436498` · [字段定义](../../DATASET.md)*
