# smyrgeorge/agent-ui

⭐ 32 · Emacs Lisp · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/smyrgeorge/agent-ui) · 个人维护

**给 Emacs 中编码 agent 提供可视化画布的包**

一个 Emacs Lisp 包：为运行在 agent-shell 中的编码 agent 提供会话底部的画布，以 30 种组件类型（进度条、清单、表格、图表、diff、Mermaid 图等）就地展示工作进展，并提供可把回答写回会话提示的交互问题组件。agent 通过 bin/agent-ui 命令行（JSON 输入输出）或 MCP 工具驱动画布。需 Emacs 29.1+ 并安装 agent-shell 与 vui 依赖；尚未上架 MELPA，从 GitHub 安装。README 注明项目处于早期开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 30 种组件类型（progress/table/chart/diff/mermaid 等），随工作进行就地更新
- 交互问题组件（choice/form/rank/approve 等），回答写回会话提示
- 通过 bin/agent-ui 命令行或 MCP 工具驱动，JSON 输入输出
- 项目仪表盘存放于仓库文件中，按需打开并周期刷新

## 适用场景

- 在 Emacs 中观察编码 agent 的计划、构建进度与测试结果
- 通过画布审批 agent 的计划或接受其代码改动
- 为项目维护可提交到仓库的自定义仪表盘

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent UI gives a coding agent running in agent-shell a canvas at the
> L22: - **Driven from the agent's shell** with one command (`bin/agent-ui`, JSON in and out), or as **MCP tools**.

## 星数曲线

```mermaid
xychart-beta
    title "smyrgeorge/agent-ui 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 1 --> 34
    line [3, 4, 5, 6, 7, 10, 19, 23, 25, 24, 26, 27, 28, 30, 31, 32, 32]
```

2026-11-28 3 → 2026-12-24 32（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2f4674bedac3` · [字段定义](../../DATASET.md)*
