# neuralforgeone/Nova-Code

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/neuralforgeone/Nova-Code) · 个人维护

**给开发者的桌面应用：并行运行多个 AI 编码代理并管理其产出**

Tauri + Rust + SolidJS 构建的桌面应用，用于并行运行 AI 编码代理：每个会话独享 git worktree、分支、终端与 diff，可观察代理每步操作（读文件、搜索、内联 diff 卡片、命令输出），并按编辑/命令设置审批级别。支持阶段式暂存、提交、推送、开 PR、跟踪 CI 检查并把失败结果回传代理。当前版本 0.1，Windows 为已测试平台，未签名，macOS/Linux 需从源码构建。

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

- 每个会话独立 git worktree 与分支，多代理互不干扰
- 一个提示同时发给 2-5 个模型，对比 diff 与 token 计数后择一保留或合并
- 内置可被代理驱动的浏览器，代理可自查运行结果
- 支持代理角色、技能、MCP 服务器、hooks、会话目标与定时任务

## 适用场景

- 让多个代理并行处理不同任务而不互相改坏文件
- 在应用内完成审查、提交、开 PR 到合并的完整流程
- 用本地模型（Ollama/LM Studio）无 key 运行编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: NovaCode is a desktop app for running AI coding agents in parallel. Every session gets its own git worktree, branch,
> L24: |Anthropic (Claude)|API key, through the Claude Agent SDK|
> L63: |`sidecar/`|The agent sidecar (Node): the event protocol, NovaCode's own tool loop, the provider adapters and the C

## 星数曲线

```mermaid
xychart-beta
    title "neuralforgeone/Nova-Code 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-06 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `3afa1accd91f` · [字段定义](../../DATASET.md)*
