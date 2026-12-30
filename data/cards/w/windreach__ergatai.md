# windreach/ergatai

⭐ 104 · TypeScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/windreach/ergatai) · 个人维护 · 中文 README

**把多个 AI 编码 agent 组成协作团队的桌面工作区**

基于 ACP（Agent Client Protocol）连接多个独立 AI 编码 agent（Claude Code、Codex、OpenCode 等），让它们在同一代码库上协作而非互相覆盖修改。核心机制包括：请求阶段的文件权限锁（仅首个持锁者成功）、每个会话独立 git worktree 隔离、YAML DAG 编排与网格通信策略、NATS JetStream 消息持久化。架构为 Electron 桌面端 + 本地 Rust 服务端（axum），agent 以子进程经 stdio 运行原生 CLI，复用已有登录与订阅。仅 Linux 完整测试，Windows 尚不支持，项目自述尚不稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ACP 原生：经 stdio 以子进程方式运行 agent 原生 CLI，登录与订阅保持本地
- 权限锁 + Git COW 快照防止多 agent 并发修改互相覆盖
- YAML DAG 编排、节点超时看门狗与 Open/Adjacent/Star 网格通信策略
- 嵌入式 NATS JetStream 事件总线，提供 REST/MCP/SSE/Prometheus 接口

## 适用场景

- 同时订阅多个编码 agent 并让它们在同一项目上分工协作
- 对多 agent 的文件修改做权限审批与 diff 侧并评审
- 用 YAML 任务图编排多个 agent 的多步骤工作流

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Ergatai is a project that connects multiple agents and helps them work together. It links independent AI
> L63: - **ACP-native** — native support for ACP; extensible to more ACP-compatible agents in the future.
> L74: over HTTP + SSE. Every agent is a child process the server launches over ACP (stdio); `claude-agent-acp` and

## 星数曲线

```mermaid
xychart-beta
    title "windreach/ergatai 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-27", "2026-12-30"]
    y-axis "stars" 26 --> 111
    line [33, 83, 94, 99, 100, 103, 104, 104]
```

2026-12-02 33 → 2026-12-30 104（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `9662ce5572da` · [字段定义](../../DATASET.md)*
