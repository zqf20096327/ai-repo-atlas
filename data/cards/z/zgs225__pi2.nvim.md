# zgs225/pi2.nvim

⭐ 26 · Lua · MIT · 推送 2026-12-24 · [GitHub](https://github.com/zgs225/pi2.nvim) · 个人维护

**Neovim 里的编码 agent 插件：自主 pursuing 目标与定时循环**

基于 pi 引擎的 Neovim 编码 agent 插件：通过 /goal 下达目标后自主调度回合，由独立评估器与用户 verify 命令判定完成，护栏机制在超支前暂停；支持 /loop 定时循环（cron/间隔）、在隔离 git worktree 中并行运行子会话并中途转向，编辑以双向 diff 呈现供接受/拒绝（diff-review 扩展为 opt-in，默认编辑直接落盘）。依赖 $PATH 中的 pi CLI（0.65.2+）与 render-markdown.nvim；模型目录与凭据配置在引擎侧 settings.json。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /goal 自主目标：独立评估器 + verify 命令 + 护栏暂停
- /loop 定时循环：cron/间隔/at，Loop Builder 表单与任务中心
- 并行子会话：独立模型与 thinking level，可选 worktree 隔离
- TypeScript 扩展机制，捆绑 13 个扩展（goal、sub-agents、todo 等）

## 适用场景

- 在 Neovim 中让 agent 自主完成一个编码目标并监督其进度
- 把周期性维护任务挂到 cron 式循环上自动执行
- 多个子会话并行改代码，用 worktree 避免相互覆盖
- 落盘前在双向 diff 中批注、修改并接受/拒绝编辑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: **π²** (pi2.nvim) is a coding agent for Neovim, built on the pi engine. Hand it a goal and it pursues it autonomous
> L79: - **Pursue a goal autonomously** — `/goal <objective> [--done <text>] [--verify <cmd>]` keeps scheduling turns unti
> L82: - **Review before it lands** — with the diff-review extension from `contrib/permission/` installed, an `edit`/`writ

## 星数曲线

```mermaid
xychart-beta
    title "zgs225/pi2.nvim 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-19", "2026-12-25"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-26 25 → 2026-12-25 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ae26ca745582` · [字段定义](../../DATASET.md)*
