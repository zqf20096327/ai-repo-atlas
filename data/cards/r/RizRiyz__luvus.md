# RizRiyz/luvus

⭐ 1,037 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/RizRiyz/luvus) · [官网](https://luvus.dev) · 个人维护 · 中文 README

**AI 编码 agent 的任务控制终端复用器**

一个面向 AI 编码 agent 的终端工作区管理工具：在单个终端内并排运行多个 agent 与 shell，自动检测支持的 agent 并在侧栏显示工作/阻塞/完成/空闲状态、token 与费用；后台服务器使会话在断开或关闭终端后继续运行，重启后恢复布局与 agent 会话；另提供 Git 感知文件树、DIFF 审查（可向 agent 发送反馈）、任务编排队列、远程 SSH 工作区、可选 Web 客户端与 9 种语言界面。面向并行使用多个编码 agent 的开发者，通过安装脚本、PowerShell、deb/rpm 包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测支持的 agent 并显示实时状态、token、费用与上下文占用
- 后台服务器支持 detach/关窗后 agent 继续运行，重启后恢复布局与会话
- Git-aware 文件树与 DIFF 审查，可向运行中的 agent 发送审查反馈
- UHP 1.0 方法注册表支持构建编排器，附 worktree 与任务队列

## 适用场景

- 在多个项目里并行运行 Claude Code、Codex 等 agent 并统一监控状态
- 关掉终端后让长任务 agent 继续跑，回来恢复现场
- 在终端内审查 agent 的代码改动并把反馈直接发给该 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Mission control for your AI coding agents.**
> L94: - **Live status** for every supported agent, plus Mission Control for usage
> L152: ## Supported agents

## 星数曲线

```mermaid
xychart-beta
    title "RizRiyz/luvus 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1013 --> 1040
    line [1015, 1016, 1015, 1017, 1019, 1020, 1021, 1022, 1024, 1025, 1024, 1025, 1026, 1030, 1033, 1036, 1038, 1037, 1037]
```

2026-11-19 1,015 → 2026-12-18 1,037（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6df5c55f2d31` · [字段定义](../../DATASET.md)*
