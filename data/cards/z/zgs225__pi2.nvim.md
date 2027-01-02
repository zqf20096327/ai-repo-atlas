# zgs225/pi2.nvim

⭐ 26 · Lua · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zgs225/pi2.nvim) · 个人维护

**Neovim 内置编码 agent：自主目标、定时循环、并行子会话与 diff 审阅**

基于 pi 引擎的 Neovim 编码 agent 插件。核心机制：/goal 让 agent 跨轮自主推进目标，由独立评估器与 verify 命令共同判定完成，guardrails 在超预算前暂停；/loop 支持间隔、cron 与 at 调度并持久化；子会话在隔离 git worktree 中并行运行并可中途转向。默认无权限拦截，可选安装 contrib/permission 的 diff-review 扩展实现写入前双向审阅；:PiDiff 无需扩展即可审阅已变更内容。要求 Neovim 0.10+ 与 pi CLI 0.65.2+，经插件管理器安装。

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

- /goal 自主目标：独立评估器 + verify 命令双重判定完成
- /loop 定时循环：间隔/cron/at 调度，任务卡与 Loop Console 任务中心
- 子会话并行：独立模型与 thinking level，git worktree 隔离
- 可选 diff-review 扩展：写入前双向 diff 编辑、批注、接受/拒绝

## 适用场景

- 在 Neovim 中给 agent 下达自主编码目标并监督其推进
- 用定时循环执行周期性维护任务（如每 15 分钟跑一轮检查）
- 并行子会话在隔离 worktree 中改不同文件互不干扰
- 写入前在双向 diff 中修改、批注并接受/拒绝 agent 的编辑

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
    x-axis ["2026-12-04", "2026-12-19", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-04 25 → 2027-01-02 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9cb6c0e50be7` · [字段定义](../../DATASET.md)*
