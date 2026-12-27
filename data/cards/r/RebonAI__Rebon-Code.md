# RebonAI/Rebon-Code

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/RebonAI/Rebon-Code) · [官网](https://reboncode.ai) · 组织维护 · 中文 README

**终端 coding agent CLI：以 agent 循环驱动 LLM 完成编码任务**

以 npm 分发的命令行编码 agent，通过带工具调用的 agent 循环驱动 LLM，提供完整 TUI。核心机制包括四种权限模式（default/plan/accept edits/auto）、后台子 agent（/agent 与 /tasks）、会话回退（/rewind）、多 agent 终端标签管理，以及经 ssh 在远程主机运行会话。以 `--acp` 可作为 stdio JSON-RPC 服务器供编辑器调用；无遥测，仅启动时检查更新。本体为 CLI，桌面/移动/Web 界面另行发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种权限模式与细粒度 allow/deny 权限、hooks、sandbox 配置
- 后台子 agent 与 /rewind 消息级回退（文件与对话一并还原）
- 多 agent 终端管理器（F2-F9 快捷键、独立权限与凭据）
- 经 ssh 的远程主机会话与 ACP stdio JSON-RPC 服务器模式

## 适用场景

- 在终端中让 agent 读写代码、执行 shell 命令完成编码任务
- 同时运行多个编码 agent 并用 worktree 隔离文件改动
- 通过 ssh 在远程机器上运行 agent，本地只保留 UI 与记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An agent CLI for coding and more — a terminal harness that drives an
> L162: - **Providers** — Anthropic, OpenAI, and OpenAI-Responses, with streaming,

## 星数曲线

```mermaid
xychart-beta
    title "RebonAI/Rebon-Code 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-27"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-11-28 19 → 2026-12-27 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `60977c623736` · [字段定义](../../DATASET.md)*
