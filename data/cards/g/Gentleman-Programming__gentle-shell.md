# Gentleman-Programming/gentle-shell

⭐ 3,205 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell) · [官网](https://gentle-ai.gentlemanprogramming.com/) · 组织维护

**面向 Pi 的编码 agent 终端工作区：编排会话、变更与审查**

构建于 Pi 之上的终端工作区，将编码 agent 的编排、任务、Git 变更与审查流程收拢在一个界面中。核心机制包括：el Gentleman 六步工作流（意图→范围→执行→可审查证据）、ODD 七步开发流程与可恢复的特性文档、按理解/风险/可恢复性路由的聚焦子代理（只读 explorer、并行 writer、独立 verifier），以及内置 diff 查看器、本地 Web 视图 Gentle Tower 和持久记忆 Engram。通过 npm 提供 MIT 许可包。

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

- 并行子代理编排：只读 explorer、并行 writer、独立 verifier，父会话负责最终结果
- Gentle Changes 聚合当前仓库及各 worktree 的未提交变更视图
- Gentle Tower 本地 Web 视图：每个会话一层楼，支持查看任务、发消息、调整权限
- ODD 流程用单一特性文档跨会话恢复进度，交接按原文引用 spec

## 适用场景

- 在终端里同时管理多个并行编码 agent 会话
- 审查 agent 产生的未提交 diff 并决定是否提交
- 高风险变更让独立 verifier 出证据后再合入
- 通过浏览器查看各会话的 agent 状态与任务进度

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21:  Your terminal can run an agent. Your workspace should help you lead it. gentle-shell is your coding agent, bringin
> L121: A bare terminal answers "what is the agent doing?" only with scrollback. gentle-shell turns your Pi session into a

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1239 --> 3383
    line [1417, 2056, 2207, 2264, 2418, 2566, 2617, 2663, 2715, 2757, 2798, 2831, 2854, 2869, 2887, 2924, 2985, 3014, 3031, 3053, 3072, 3102, 3127, 3152, 3172, 3193, 3205]
```

2026-11-07 1,417 → 2026-12-07 3,205（+1,788）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e70c32878712` · [字段定义](../../DATASET.md)*
