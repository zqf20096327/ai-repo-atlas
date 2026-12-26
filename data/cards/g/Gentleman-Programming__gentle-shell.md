# Gentleman-Programming/gentle-shell

⭐ 3,560 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell) · [官网](https://gentlemanprogramming.com/gentle-shell/) · 组织维护

**面向 Pi 的编码 agent 终端工作区：并行子代理、审查与内存一体化**

gentle-shell 是构建在 Pi 之上的编码 agent 工作区，以终端界面（npm 包形式分发）提供：父会话按比例路由将任务分派给只读探索者、并行写入者与独立验证者，并通过 Native review 提供风险定界的证据与 bounded correction path。配套组件包括 Gentle Changes（跨 worktree 的未提交变更视图）、Gentle Tower（127.0.0.1 本地 web 面板）与 Engram 持久内存。ODD 工作流可配置开关，宣称无投资者、无付费墙，靠 GitHub Sponsors 资助。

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

- 父会话+只读探索者/并行写入者/独立验证者的分派结构
- Gentle Changes 聚合当前仓库与子代理 worktree 的未提交变更
- Gentle Tower 本地 web 视图：按会话展示任务、消息与用量，仅监听 127.0.0.1 并带 per-launch token
- README 给出与 Codex CLI 的内部基准对比数据（自述 n=1 本地基准）

## 适用场景

- 在同一终端里同时运行多个编码子代理并查看各自状态与 diff
- 对高风险变更引入独立验证者并留存证据供人工审查
- 中断后依赖 feature 文档与持久内存恢复跨会话工作

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21:  Your terminal can run an agent. Your workspace should help you lead it. gentle-shell is your coding agent, bringin
> L121: A bare terminal answers "what is the agent doing?" only with scrollback. gentle-shell turns your Pi session into a

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2960 --> 3608
    line [3014, 3031, 3053, 3072, 3102, 3127, 3152, 3172, 3193, 3205, 3278, 3343, 3365, 3392, 3408, 3420, 3443, 3453, 3481, 3491, 3496, 3512, 3523, 3526, 3540, 3548, 3554]
```

2026-11-27 3,014 → 2026-12-26 3,554（+540）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cc7d0cbb6fbe` · [字段定义](../../DATASET.md)*
