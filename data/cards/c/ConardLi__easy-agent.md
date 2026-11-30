# ConardLi/easy-agent

⭐ 1,032 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ConardLi/easy-agent) · 个人维护 · 中文 README

**终端编码 Agent 运行时：读写代码、跑命令并控制权限**

以 CLI/SDK/RPC/ACP/桌面客户端多种形态提供同一个 Agent 运行时，包含模型连接、执行循环、工具、上下文、权限与会话管理。默认 Agent 可探索代码、编辑文件、执行命令，受 allow/ask/deny 权限规则、工作区信任与可选 OS 级沙箱约束；支持子 Agent、任务图、检查点回滚、MCP、skills、hooks 与插件扩展。分层代码结构配学习文档，便于自行构建或定制 Agent。需 Node.js 22+。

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

- 同一运行时通过 CLI、SDK、JSON-RPC、ACP（Zed/JetBrains）与桌面客户端使用
- 多层安全机制：权限规则、Plan/Auto 模式、工作区信任、路径边界、fail-closed 沙箱
- 支持子 Agent、后台任务、Git worktree 隔离与 Agent Teams
- 扩展系统：MCP、skills、hooks、插件与静态 marketplace

## 适用场景

- 在不熟悉的代码库中定位实现并理解调用流程
- 让 Agent 做多文件修改并用 /rewind 回滚不满意的变更
- 在 CI 或 shell 脚本中用 eagent -p 获取 JSON/NDJSON 输出
- 通过 MCP 和自定义工具接入自己的工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An open-source Agent Harness for configuring and running agents through a CLI, SDK, RPC/ACP, and desktop client.
> L7: Easy Agent (`eagent`) brings model connections, the execution loop, tools, context, permissions, sessions, and exten
> L66: - Interfaces: interactive terminal UI, headless text/JSON/NDJSON output, an embeddable session SDK (`eagent/sdk`), 

## 星数曲线

```mermaid
xychart-beta
    title "ConardLi/easy-agent 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1015 --> 1033
    line [1016, 1018, 1019, 1020, 1016, 1024, 1028, 1029, 1030, 1031, 1030, 1031, 1030, 1032, 1032]
```

2026-10-28 1,016 → 2026-11-30 1,032（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cf9e30492531` · [字段定义](../../DATASET.md)*
