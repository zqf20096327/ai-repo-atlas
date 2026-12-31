# Gentleman-Programming/gentle-shell

⭐ 3,599 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell) · [官网](https://gentlemanprogramming.com/gentle-shell/) · 组织维护

**Pi 终端编码 agent 的工作台：编排、评审、内存与权限一体化**

面向 Pi 终端环境的编码 agent 工作台，把 agent 编排、并行子 agent（只读探索者、并行写入者、独立验证者）、未提交变更的 diff 视图、持久化记忆（Engram）与权限控制整合到一个终端界面。核心机制包括 ODD（Organic Driven Development）七步流程、按任务风险与可恢复性做比例化路由、针对高风险项的独立评审器，以及本地浏览器视图 Gentle Tower 可视化各会话。通过 npm 分发，MIT 许可，需运行在 Pi 之上。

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

- 父子会话的子 agent 编排：只读探索、并行写入、独立验证，各返回结果给父会话
- Gentle Changes：汇总会话与各 worktree 的未提交变更，双栏 diff 查看
- Gentle Tower：本地 127.0.0.1 网页视图，按楼层展示各会话的 agent 状态
- Engram 持久记忆与特性文档，使进度可跨会话恢复

## 适用场景

- 在终端里同时运行多个编码 agent 并跟踪各自的改动与状态
- 对高风险改动强制走独立验证者的评审流程
- 在浏览器里查看各 agent 会话进度、任务列表与产物
- 中断后依据特性文档与记忆恢复跨会话的工作进度

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L21:  Your terminal can run an agent. Your workspace should help you lead it. gentle-shell is your coding agent, bringin
> L78: Bring in help without losing the thread. Focused package-owned Pi agents can map a codebase, implement a bounded ch

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3053 --> 3648
    line [3102, 3127, 3152, 3172, 3193, 3205, 3278, 3343, 3365, 3392, 3408, 3420, 3443, 3453, 3481, 3491, 3496, 3512, 3523, 3526, 3540, 3548, 3554, 3560, 3568, 3590, 3599]
```

2026-12-02 3,102 → 2026-12-31 3,599（+497）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `5fff7974efe5` · [字段定义](../../DATASET.md)*
