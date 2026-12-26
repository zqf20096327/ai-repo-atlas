# smyrgeorge/agent-ui

⭐ 32 · Emacs Lisp · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/smyrgeorge/agent-ui) · 个人维护

**为 Emacs 中编码 agent 提供画布式工作可视化的包**

Agent UI 是一个 Emacs Lisp 包，为运行在 agent-shell 中的编码 agent 提供会话底部的画布：以进度条、清单、表格、图表、diff、图示等 30 种组件类型就地更新展示 agent 的工作进展，并通过选择、确认、表单等问答组件将用户输入回传到会话提示。驱动方式为 bin/agent-ui 命令（JSON 进出）或 MCP 工具；另支持仓库内提交的项目仪表盘，可导出 SVG/PDF，终端与图形帧均可用。尚未上 MELPA，需从 GitHub 安装，依赖 Emacs 29.1+ 与 agent-shell、vui。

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

- 30 种展示与问答组件，随工作进展就地更新
- 通过 bin/agent-ui 命令或 MCP 工具驱动，JSON 进出
- 项目仪表盘以 .el 文件存于仓库，按需打开并定期刷新
- 每个组件可跟随命令、文件或轮询作为数据源

## 适用场景

- 让编码 agent 在 Emacs 会话中可视化展示计划、构建进度与测试结果
- 通过选择、表单等方式与 agent 交互确认方案或变更
- 为项目维护可提交到仓库的服务状态/CI 仪表盘

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent UI gives a coding agent running in agent-shell a canvas at the
> L22: - **Driven from the agent's shell** with one command (`bin/agent-ui`, JSON in and out), or as **MCP tools**.
> L91: - agent-shell and vui, installed

## 星数曲线

```mermaid
xychart-beta
    title "smyrgeorge/agent-ui 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 1 --> 34
    line [3, 4, 5, 6, 7, 10, 19, 23, 25, 24, 26, 27, 28, 30, 31, 32, 32]
```

2026-11-28 3 → 2026-12-26 32（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dfdc958e921d` · [字段定义](../../DATASET.md)*
