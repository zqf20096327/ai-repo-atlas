# joshuagemvicente/habi

⭐ 4 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/joshuagemvicente/habi) · [官网](https://habicli.cc) · 个人维护

**给开发者的终端编码 agent 编排器：线程、审批与委托集中管理**

habi 是一个终端 TUI 工具，把用户已安装并登录的编码 agent CLI（Claude Code、Codex、Gemini CLI 等）以线程形式运行在同一界面下，通过 ACP 协议适配各类 agent。它自身不调用模型 API，只负责线程管理、审批流、共享后台服务（Unix socket）与跨 agent 委托。提供四种权限模式（默认 Supervised）、git worktree 支持、会话恢复与内应用 agent 安装器。处于 early alpha，原生 Windows 未测试，不做 commit/push。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 ACP 协议接入多种编码 agent CLI，且不自行调用模型 API
- 共享后台 Unix-socket 服务，多终端查看同一线程
- Supervised/Auto-accept/Auto/Full access 四级权限模式
- worktree 管理与跨 agent 的 delegate_task 委托

## 适用场景

- 在同一个终端界面并行管理多个编码 agent 会话
- 需要对 agent 的命令与文件修改进行审批控制
- 在多个 git worktree 间分发 agent 任务

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: habi is a terminal orchestrator that runs your coding agents in threads, with a shared background service,
> L9: and the login. habi owns the threads, the approvals, the background service and the screen. It never
> L10: calls a model API itself.

## 星数曲线

```mermaid
xychart-beta
    title "joshuagemvicente/habi 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e7c08d9a32de` · [字段定义](../../DATASET.md)*
