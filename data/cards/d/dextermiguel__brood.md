# dextermiguel/brood

⭐ 18 · Elixir · MIT · 推送 2026-12-13 · [GitHub](https://github.com/dextermiguel/brood) · [官网](https://broodagent.com) · 个人维护

**Elixir/OTP 守护进程上运行的多 agent 编码集群调度框架**

本地 code-mode 编码 agent harness：单个 Elixir/OTP 守护进程监督一组具名持久化 agent lane（orchestrator/researcher/implementer/curator 模板），lane 间以真实消息传递任务，可各自配置模型与隔离 git worktree。核心工具是持久化 Elixir REPL（elixir_repl），带按调用 token 记账、可逆的上下文修剪与就地压缩。通过终端 TUI、浏览器 UI 或 Telegram 操作，支持无头驱动 Claude Code/Codex 等 CLI 订阅、云 API 及本地模型。安装脚本支持 macOS 与 Linux，源码构建需 Go 与 Elixir。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单守护进程监督持久化 agent lane，崩溃仅重启单 lane 并可恢复运行
- 按 token 成本记账的上下文修剪与压缩，JSONL 转录不可变可回溯
- 唯一工具为持久化 Elixir REPL，支持 MCP 服务器、技能与热加载扩展
- 订阅登录导入：无头驱动已有 Claude Code/Antigravity/Codex 订阅

## 适用场景

- 让多个编码 agent 分工协作完成实现与研究任务
- 复用已有的 Claude Code/Codex 订阅跑 agent 集群
- 在自有硬件上用本地模型运行编码 agent
- 通过 Telegram 或浏览器远程操控终端 agent

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A swarm of durable coding agents on one Elixir/OTP daemon.**
> L25: Brood is a local, code-mode coding harness. One daemon supervises a **brood** of named agent lanes — an orchestrato

## 星数曲线

```mermaid
xychart-beta
    title "dextermiguel/brood 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4 --> 19
    line [5, 13, 15, 16, 18, 18]
```

2026-12-09 5 → 2026-12-17 18（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6060cd94bf05` · [字段定义](../../DATASET.md)*
