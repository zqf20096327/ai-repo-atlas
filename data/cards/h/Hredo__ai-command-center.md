# Hredo/ai-command-center

⭐ 11 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Hredo/ai-command-center) · 个人维护

**本地桌面控制台：集中管理你的 AI 模型、CLI 代理与项目**

基于 Electron 的 Windows/macOS/Linux 桌面应用，把分散的 AI 工作流收拢到本地：一个控制台访问 32 家 API 提供商的 8,000+ 模型、已安装的命令行代理（Claude Code、Codex、Aider、OpenCode 等）和 Ollama 本地模型；提供花费/令牌/延迟分析、多窗格工作台、Git 图形与终端、代理任务看板与并行 worktree、配额预算与提醒。密钥用系统凭据库加密，无服务器、无账号、无遥测。附带的 Laya 本地路由模型按任务类型自动选择模型/提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一控制台接入 32 家 API 提供商、多个 CLI 代理与 Ollama 本地模型
- 花费/令牌/延迟/错误率分析，覆盖应用外启动的会话
- 代理任务看板、每任务独立 worktree、Code Arena 多代理对比
- Laya 本地路由模型（CPU-only PyTorch，约 1.5GB）自动选择模型与提供商

## 适用场景

- 集中查看和管理我用过的所有 AI 模型与命令行代理
- 同时跑多个代理任务，用看板审批权限和审查 diff
- 追踪我在各处的 API 花费、配额和用量
- 同一提示词发给多个模型并排对比结果

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: A local command center for your AIs, your agents and your projects.
> L32: - **Access to your AIs** — 8,000+ models from 32 API providers, whichever command-line
> L44: history lives in your own files. There is no server, no account to create, no telemetry.

## 星数曲线

```mermaid
xychart-beta
    title "Hredo/ai-command-center 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-22", "2026-10-25", "2026-12-04", "2026-12-15", "2026-12-17"]
    y-axis "stars" 3 --> 12
    line [4, 5, 6, 10, 11, 11]
```

2026-10-18 4 → 2026-12-17 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `253073a1175a` · [字段定义](../../DATASET.md)*
