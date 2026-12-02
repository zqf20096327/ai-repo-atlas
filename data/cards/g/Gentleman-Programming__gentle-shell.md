# Gentleman-Programming/gentle-shell

⭐ 3,102 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell) · [官网](https://gentle-ai.gentlemanprogramming.com/) · 组织维护

**为 Pi 终端 agent 提供工作区：并行 agent、diff、记忆与权限管理**

面向 Pi 的终端工作区，把编码 agent 的运行纳入受控流程：一个父会话按比例路由任务给只读探索者、并行写入者或独立验证者，并提供实时代理状态、Git 变更查看（含 worktree 分组）、原生审查（4R 视角、风险分级）以及通过 Engram 记忆跨会话恢复的功能文档。ODD 工作流默认开启且可配置。安装为 npm 包，另提供本地 Web 视图 Gentle Tower（仅监听 127.0.0.1）可视化各会话。附基准数据均为单次运行（n=1）。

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

- 按理解/风险/可恢复性路由任务：内联、探索者、并行写入者或独立验证者
- Gentle Changes 汇总主仓库与子 agent worktree 的未提交变更
- Gentle Tower 本地 Web 视图按楼层展示会话状态、任务与产物
- 功能文档镜像到 Engram 记忆，跨会话恢复进度

## 适用场景

- 同时运行多个编码 agent 并跟踪各自改动
- 高风险变更要求独立验证与证据审查
- 长任务中断后从功能文档与记忆中续做

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21:  Your terminal can run an agent. Your workspace should help you lead it. gentle-shell is your coding agent, bringin
> L78: Bring in help without losing the thread. Focused package-owned Pi agents can map a codebase, implement a bounded ch
> L121: A bare terminal answers "what is the agent doing?" only with scrollback. gentle-shell turns your Pi session into a

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 1249 --> 3270
    line [1494, 1503, 1513, 1518, 1417, 2056, 2207, 2264, 2418, 2566, 2617, 2663, 2715, 2757, 2798, 2831, 2854, 2869, 2887, 2924, 2985, 3014, 3031, 3053, 3072, 3102]
```

2026-10-30 1,494 → 2026-12-02 3,102（+1,608）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `97fc0404e54a` · [字段定义](../../DATASET.md)*
