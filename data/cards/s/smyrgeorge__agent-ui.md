# smyrgeorge/agent-ui

⭐ 35 · Emacs Lisp · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/smyrgeorge/agent-ui) · 个人维护

**给 Emacs 中 coding agent 提供实时画布的包**

Emacs Lisp 包，为运行在 agent-shell 中的编码 agent 在会话窗格底部提供一个画布：以进度条、清单、表格、图表、diff、图示和提问等 30 种组件实时展示 agent 工作过程，用户的回答回写进会话提示。通过 bin/agent-ui 命令行（JSON 进出）或 MCP 工具驱动，经 emacsclient 到达 Emacs 服务端。依赖 Emacs 29.1+、agent-shell 与 vui；部分组件可选 mmdc、LaTeX、curl、rsvg-convert。尚未上 MELPA，需从 GitHub 安装。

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

- 30 种展示与提问组件，原位更新而非滚出对话
- 命令行（bin/agent-ui，JSON 进出）与 MCP 工具两种驱动方式
- 提问组件（choice/confirm/form/rank 等）答案回写会话提示
- 项目仪表盘以文件形式存于仓库，可导出 PDF

## 适用场景

- 在 Emacs 中查看 coding agent 的构建进度、测试与计划
- 通过表单或选项向 agent 回答问题并继续会话
- 为项目维护一个随仓库提交的仪表盘

## 场景标签

 · 领域:开发工具/agent 基础设施

## 证据(README 行号)

> L5: Agent UI gives a coding agent running in agent-shell a canvas at the
> L22: - **Driven from the agent's shell** with one command (`bin/agent-ui`, JSON in and out), or as **MCP tools**.
> L90: - Emacs 29.1 or later, running as a server (`M-x server-start`): the command reaches Emacs through `emacsclient`.

## 星数曲线

```mermaid
xychart-beta
    title "smyrgeorge/agent-ui 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 37
    line [10, 19, 23, 25, 24, 26, 27, 28, 30, 31, 32, 34, 35, 35]
```

2026-12-04 10 → 2027-01-02 35（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `31b35da5ad11` · [字段定义](../../DATASET.md)*
