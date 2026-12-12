# ugurboz/openchef

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/ugurboz/openchef) · [官网](https://openchef-agent.vercel.app) · 组织维护

**把已付费的 AI 编码订阅编排成协作团队的本地调度器**

Rust 编写的本地 AI 编码代理编排器：用户向常驻的 lead（Chef）提出请求，Chef 制定计划并分发给 Claude Code、Codex 或 Antigravity CLI，在配额限制内并行运行，通过真实命令验证步骤、由不同提供商的代理交叉评审，通过后合并。每个任务在独立 worktree/分支中隔离，支持按配额路由与故障转移、无人值守模式及 macOS/Linux 的 OS 级沙箱。状态：尚未发布正式包，需从源码构建；平台支持 macOS、Linux 与 Windows（Windows 沙箱仍在完善）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 CLI 编排：Claude Code、Codex、Antigravity 实时会话、恢复与中断
- 配额管理：按重要性与剩余配额路由，限额触发故障转移，重置后恢复
- 验证决定完成：命令（cargo test/pytest/npm test）通过且提交才算完成
- 隔离机制：git 项目用 worktree/分支，非 git 目录用私有 shadow 仓库支持 undo

## 适用场景

- 把多个已订阅的 AI 编码 CLI 组成一个分工协作的团队
- 并行执行相互独立的步骤并由不同提供商互相评审
- 夜间无人值守运行，事后查看报告与延迟请求

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: You talk to one lead, **Chef**. Chef plans the work with you, hands each step to the CLI
> L29: and model that fits it best and still has quota, runs several of them at once within the
> L30: limits you set, has every result **verified by real commands** and **reviewed by an agent

## 星数曲线

```mermaid
xychart-beta
    title "ugurboz/openchef 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a0309bf7e9c9` · [字段定义](../../DATASET.md)*
