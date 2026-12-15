# gosuda/dalgona

⭐ 59 · Go · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/gosuda/dalgona) · [官网](https://dalgona.si) · 个人维护

**给开发者的多后端编码 agent 运行框架：TUI/Web/桌面三端**

Go 编写的编码 agent 运行框架，提供两个二进制：`dal` 进程内运行于终端/SSH/tmux；`dalgona` 增加用户级守护进程、Web UI、Gio 桌面客户端、Starlark 编排工作流、远程 runner、MCP 工具与 Agent Client Protocol 端点。核心机制包括 append-only JSONL 线程日志（Pebble 镜像、崩溃可恢复、SHA-256 快照恢复）、首个流式 delta 前的多后端降级、隔离 git worktree 与原子三方合并。需从源码构建，依赖 Go 工具链；Web UI 需 Node/pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个内置模型后端与 5 种 runner（docker/modal/cloudflare 等），首 delta 前降级
- append-only JSONL 线程日志，Pebble 镜像与快照恢复机制
- Starlark 工作流（boost/teamwork/swarm）配合隔离 worktree 与原子合并
- TUI、Web、Gio 桌面三端，含 ACP 端点与 MCP 工具接入

## 适用场景

- 在终端里以多后端降级链运行编码 agent 会话
- 通过 Starlark 工作流编排多 agent 协作任务
- 在远程机器上运行工具并在本地合并补丁
- 在编辑器中通过 ACP 协议接入 agent

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: `dal` and `dalgona` give you a coding harness that keeps thread history append-only, terminal scrollback stable, an
> L15: - **Pre-delta fallback:** Supports 19 built-in model providers (`anthropic`, `antigravity`, `chatgpt`, `commandcode

## 星数曲线

```mermaid
xychart-beta
    title "gosuda/dalgona 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 58 --> 60
    line [59, 59]
```

2026-12-14 59 → 2026-12-15 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `45be73b4f922` · [字段定义](../../DATASET.md)*
