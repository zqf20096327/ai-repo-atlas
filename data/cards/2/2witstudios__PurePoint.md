# 2witstudios/PurePoint

⭐ 28 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/2witstudios/PurePoint) · [官网](https://PurePoint.dev) · 组织维护

**让多个编码 Agent 并行分工协作的多路复用工作台**

面向已订阅编码 Agent 的开发者的开源多路复用器：把 Claude Code、Codex、OpenCode 等 ACP Agent 以聊天形式接入同一工作区，每个任务分配独立 git worktree 与分支，子任务可派生子 worktree 形成堆叠 PR；Agent、终端、文件、diff 与浏览器以面板/标签组织。设备间点对点端到端加密组网，无托管中继与账号；Agent 常驻于持有代码的机器，可从 iPhone/iPad 监控与审批。附 `pu` CLI（21 条命令，支持 JSON 输出）与 BYO Agent Kit Rust crate。桌面应用覆盖 macOS/Windows，Linux 以 daemon 运行；项目声明处于早期开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个任务独立 git worktree 与分支，子任务生成堆叠 PR
- 支持 Claude Code、Codex、OpenCode、Pi 及任意 ACP Agent，无托管模型与账号
- Mac/Windows/iPad/iPhone 与 Linux 服务器端到端加密组网，无托管中继
- `pu` CLI 全命令支持 --json，附 BYO Agent Kit Rust 聊天层 crate

## 适用场景

- 让多个已付费编码 Agent 同时分工处理功能、缺陷与测试
- 把长任务放在服务器上过夜运行，从手机审批与查看
- 把大改动拆成小 PR 逐个审查合并

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: PurePoint is the multiplexer for coding agents: agents, terminals, files and a browser in one workspace, across all 
> L74: Use the best agent for each job, and switch when a better one ships. PurePoint works with Claude Code, Codex, OpenC

## 星数曲线

```mermaid
xychart-beta
    title "2witstudios/PurePoint 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-25", "2027-01-02"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-12-03 27 → 2027-01-02 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f51b0add7c0d` · [字段定义](../../DATASET.md)*
