# surajaswal29/dispatch-t

⭐ 4 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/surajaswal29/dispatch-t) · [官网](https://surajaswal29.github.io/dispatch-t/) · 个人维护

**让开发者并行管理多个 Claude Code 会话的 macOS 终端**

面向 macOS 开发者的多会话终端：每个窗格是带个人配置的 zsh shell，通过监听 Claude Code 的 hooks 标记各会话为 working/needs you/done 三种状态。集中管理权限请求队列（侧边栏批准/拒绝、Dock 角标与通知）、按任务自动创建 git worktree、排队发送指令、在 diff 中按行给 Claude 留注、显示 5 小时/7 天用量与上下文成本。通过 --settings 注入 hooks，不修改全局 ~/.claude 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 集中权限队列：任意会话的命令请求在侧边栏统一批准/拒绝并通知
- 按任务自动创建 git worktree，各会话独立 tab 与 PORT
- 基于 Claude Code hooks 的会话状态追踪（working/needs you/done）
- 显示用量限额、上下文、成本与缓存时间

## 适用场景

- 同时在多个 tab 给 Claude Code 派任务并集中处理权限请求
- 用 git worktree 隔离多个并行编码任务
- 在 diff 视图中按行向 Claude 反馈修改意见

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Dispatch is the terminal we built to fix that. Every pane is a normal zsh shell
> L14: with your own config. On top of that, Dispatch listens to Claude Code's hooks and
> L98: supports Claude Code only. Other agent CLIs should be easy to add, because all

## 星数曲线

```mermaid
xychart-beta
    title "surajaswal29/dispatch-t 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `25ffe523773f` · [字段定义](../../DATASET.md)*
