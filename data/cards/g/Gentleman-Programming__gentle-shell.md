# Gentleman-Programming/gentle-shell

⭐ 3,599 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell) · [官网](https://gentlemanprogramming.com/gentle-shell/) · 个人维护

**面向开发者的终端编码 agent 工作区：编排、审查、并行任务**

gentle-shell 是为 Pi 构建的终端工作区，把编码 agent 纳入可控的开发流程：提供父子会话编排（只读探索者、并行写入者、独立验证者）、会话内未提交变更的 diff 视图、持久记忆（Engram）、权限控制，以及本地浏览器视图 Gentle Tower 按楼层展示各会话状态。内置 ODD（Organic Driven Development）工作流与按风险比例路由的任务分配规则，并给出本地基准数据。通过 npm 分发，MIT 许可，由 GitHub Sponsors 资助。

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

- 父子会话编排：只读探索、并行写入、独立验证并回传结果
- Gentle Changes 查看本会话及子 agent 各 worktree 的未提交 diff
- ODD 七步工作流与特征文档，中断后可跨会话恢复
- Gentle Tower 本地 web 视图（仅监听 127.0.0.1，带一次性 token）

## 适用场景

- 在同一终端界面里并行运行多个编码 agent 并掌控其改动
- 对高风险变更运行独立验证并审查证据
- 在浏览器里查看每个 agent 会话的进度并向其发送消息

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L21:  Your terminal can run an agent. Your workspace should help you lead it. gentle-shell is your coding agent, bringin
> L121: A bare terminal answers "what is the agent doing?" only with scrollback. gentle-shell turns your Pi session into a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ca96e38e269a` · [字段定义](../../DATASET.md)*
