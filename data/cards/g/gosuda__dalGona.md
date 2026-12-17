# gosuda/dalGona

⭐ 56 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/gosuda/dalGona) · [官网](https://dalgona.si) · 个人维护

**多端编码 agent 运行框架：TUI/Web/桌面一体**

以 Go 编写的编码 agent harness，提供两个二进制：`dal` 在终端/SSH/tmux 单进程运行；`dalgona` 提供守护进程、Web UI、Gio 原生桌面客户端、远程 runner 与 daltoki 工作流。核心机制包括首次流式 delta 前的多 provider 账号/模型回退、append-only JSONL 崩溃安全日志与 SHA-256 快照恢复、Starlark 工作流（boost/teamwork/swarm）配合隔离 git worktree 与三方合并。安装需 Go/just，Web UI 另需 Node 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 11 个 OAuth provider 登录与 API key，首 delta 前多槽位回退
- append-only JSONL 日志 + Pebble 镜像，80% 占用前零 LLM 压缩
- Starlark 工作流：隔离 git worktree、编译期 writes 检查、git apply --3way 合并
- TUI/Web/Gio 桌面三端，支持 ACP 编辑器接入与远程 runner/cloud box

## 适用场景

- 在终端或 SSH 中以单进程运行编码 agent 线程
- 用守护进程加 Web/桌面客户端管理多端会话
- 在远程 runner box 执行工具并在本地三方合并补丁
- 用 Starlark 工作流编排 boost/teamwork/swarm 多 agent 任务

## 场景标签

`编码 Agent` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Use `dal` to work in a terminal, over SSH or in `tmux`. It runs in one process. Use `dalgona` when you need a daemo
> L85: - Sign in with 11 OAuth providers (`antigravity`, `anthropic`, `chatgpt`, `copilot`, `cursor`, `devin`, `kimi`, `mu


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0e8266c664e4` · [字段定义](../../DATASET.md)*
