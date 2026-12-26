# mwhobrey/clatterforge

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/mwhobrey/clatterforge) · [官网](https://mwhobrey.github.io/clatterforge/) · 个人维护

**本地优先的编码代理管控台：审批范围、隔离执行、人工审查后才落地**

本地优先的编码代理协调工具：用户批准任务范围后，受支持的编码 CLI（如 Codex、Cursor）在隔离的 Git worktree 中以受监督的进程树运行，带超时、取消与全局停止；独立验证器判定通过与否，用户审查 diff、日志与验证结果后手动应用为未暂存修改或新分支提交/PR。提供桌面应用（Windows/macOS/Linux）、CLI、HTTP API 与 MCP server 驱动同一任务生命周期。当前为 alpha 阶段，需自备 Git 与已登录的编码 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 审批绑定到确切的任务分配，变更需重新审批
- 独立验证器判定结果，不信任代理自述
- 桌面应用、CLI（clatterforge/clforge/clatter）、HTTP API 与 MCP server 共用同一任务生命周期
- 可选本地模型（经 Ollama 服务）做多步规划，默认内置路由器无需模型

## 适用场景

- 让编码代理改代码，但要求每次变更经我审查 diff 后才落地
- 为代理运行保留指令与独立验证的完整记录
- 在隔离 worktree 中并行运行受监督的编码任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Clatterforge is a local-first forge for coding agents. You approve the scope. Supported coding CLIs work in an isola
> L32: The desktop app, CLI (`clatterforge`, `clforge`, `clatter`), authenticated HTTP API and MCP server all drive the sa
> L57: - **A supported coding CLI**, such as Codex or Cursor, installed and signed in with its own instructions. Clatterfo

## 星数曲线

```mermaid
xychart-beta
    title "mwhobrey/clatterforge 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2daed29c8e97` · [字段定义](../../DATASET.md)*
