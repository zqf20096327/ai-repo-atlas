# tuffcode-net/tuffcode

⭐ 4 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tuffcode-net/tuffcode) · [官网](tuffcode.net) · 个人维护

**Windows/Linux 桌面端 agentic coding 应用，本地运行多个编程 agent**

Electron 桌面应用，将编程 agent 运行在用户真实仓库的隔离 git worktree 中，每个线程独立分支互不冲突。通过本机已装的 provider CLI（Claude Code、Codex）或任意 OpenAI 兼容端点调用模型，密钥用 Electron safeStorage 加密封存。功能覆盖多线程并行、子 agent（explorer/reviewer/worker 等）、Council 多模型评审、MCP 服务器管理、brain 记忆系统、diff 审查、checkpoint 回滚、内置终端与手机远程配对。Windows 提供 NSIS 安装包，Linux 提供 AppImage 与 deb。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个线程在 tuffcode/<threadId> 分支的独立 git worktree 中运行
- 支持 Claude/ChatGPT 订阅 CLI、API key、OpenAI 兼容端点与本地模型（Ollama、LM Studio、vLLM）
- 子 agent 体系与 Council 模式：planner 拆任务、worker 并行、跨模型家族 reviewer 审查
- MCP 服务器管理，支持 stdio/HTTP 传输与 OAuth 2.1 + PKCE 认证

## 适用场景

- 在同一窗口并行管理多个仓库的编程 agent 任务
- 用隔离 worktree 让 agent 改代码而不污染本地检出
- 通过 MCP 接入外部工具并统一管理凭证
- 配对手机远程查看线程、回复审批请求

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Local-first desktop app for agentic coding on Windows and Linux. One window, many agents, your
> L6: Tuffcode runs coding agents against your real repositories in isolated git worktrees. It uses
> L16: - **Providers.** Claude subscription through the installed CLI, ChatGPT subscription through

## 星数曲线

```mermaid
xychart-beta
    title "tuffcode-net/tuffcode 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `7de599cab36a` · [字段定义](../../DATASET.md)*
