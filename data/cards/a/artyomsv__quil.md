# artyomsv/quil

⭐ 35 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/artyomsv/quil) · [官网](https://quil.cc/) · 个人维护

**面向 AI 开发者的终端复用器：重启后恢复工作区与 AI 会话**

用 Go 编写的跨平台终端复用器（Linux/macOS/Windows），以项目为单位组织标签与面板，支持类型化面板（Claude Code、OpenCode、Codex、shell 等）。核心机制：重启后从快照恢复全部面板、工作目录与 AI 会话（按 session id 自动续接）；内置 MCP server，使 agent 可列出面板、读取输出、发送按键；通过 ssh 在远程主机运行面板，本地仅作无状态查看端；支持将 agent 面板放入按面板隔离的 Docker 容器或 Docker Sandboxes microVM。远程主机仅支持 Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 重启后恢复整个工作区并按 session id 自动续接 AI 会话
- 内置 MCP server，agent 可列出面板、读取输出、发送按键
- 通过单一 ssh 通道在远程主机运行面板，无需预先安装服务端
- 按面板 Docker 容器隔离 agent 运行，.git 关键路径只读挂载

## 适用场景

- 管理同一项目中并行运行的多个 AI 编码会话
- 笔记本合盖后在远程 GPU 主机上保持 agent 任务运行
- 重启机器后一键找回所有面板、布局与 AI 对话
- 在隔离容器中运行有文件访问权限的 agent

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L11: A terminal multiplexer built for developers who orchestrate 5–10 sessions per project across AI assistants, build w
> L181: `--dangerously-skip-permissions` is how an agent gets useful, and it is also how

## 星数曲线

```mermaid
xychart-beta
    title "artyomsv/quil 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-20", "2026-12-21"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 31, 32, 34, 35, 35]
```

2026-11-22 28 → 2026-12-21 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f9cf59829d1e` · [字段定义](../../DATASET.md)*
