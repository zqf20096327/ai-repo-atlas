# ConardLi/easy-agent

⭐ 1,032 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ConardLi/easy-agent) · 个人维护 · 中文 README

**面向开发者的开源终端编码 Agent 运行时（CLI/SDK/RPC/桌面端）**

以 `eagent` 命令提供的 Agent Harness：将模型连接、执行循环、工具、上下文、权限与会话、扩展整合进一个运行时，默认 Agent 可探索代码、编辑文件并运行命令，受权限规则、工作区信任与可选 OS 级沙箱约束。代码按模型通信、agent 循环、工具、权限、上下文等分层组织并配套学习文档。支持 SDK/RPC/ACP 嵌入与 headless JSON/NDJSON 输出；沙箱在 Windows 不可用，需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- allow/ask/deny 权限规则、Plan/Auto 模式与 macOS Seatbelt / Linux bubblewrap 沙箱
- 支持 MCP、skills、自定义 agents、hooks、plugins 等扩展系统
- 通过 SDK、JSON-RPC (`--rpc`)、ACP (`--acp`) 嵌入应用及 Zed/JetBrains 编辑器
- 会话持久化、文件检查点 `/rewind`、子代理与 Git worktree 隔离

## 适用场景

- 在终端中探索陌生代码库并做多文件修改后回滚
- 通过 `eagent -p` 在 CI 或脚本中获取 JSON/NDJSON 输出
- 用 MCP/hooks/plugins 接入自己的工具链
- 基于分层源码构建或定制自己的 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: An open-source Agent Harness for configuring and running agents through a CLI, SDK, RPC/ACP, and desktop client.
> L7: Easy Agent (`eagent`) brings model connections, the execution loop, tools, context, permissions, sessions, and exten

## 星数曲线

```mermaid
xychart-beta
    title "ConardLi/easy-agent 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1030 --> 1034
    line [1031, 1032, 1031, 1032, 1031, 1032, 1031, 1032, 1033, 1032, 1032]
```

2026-12-04 1,031 → 2027-01-02 1,032（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `feb12129e13a` · [字段定义](../../DATASET.md)*
