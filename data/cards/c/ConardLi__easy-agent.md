# ConardLi/easy-agent

⭐ 1,031 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ConardLi/easy-agent) · 个人维护 · 中文 README

**开发者的终端编码 agent 运行时：权限规则+沙箱下探索、编辑代码**

Easy Agent（eagent）是一个开源 Agent Harness，将模型连接、执行循环、工具、上下文、权限、会话与扩展整合为一个运行时，可通过 CLI、SDK、RPC/ACP 与桌面客户端使用同一核心。默认 Agent 可在权限规则、工作区信任与可选 OS 级沙箱下探索代码、编辑文件、运行命令；支持 MCP、skills、子 agent、hooks、插件等扩展系统。需要 Node.js 22+，Windows 无沙箱；macOS/Linux 沙箱依赖 bubblewrap/socat/rg 等外部工具。代码按分层组织，附文档说明安全机制，便于自行构建或定制 agent。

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

- CLI/SDK/RPC/ACP/桌面客户端共用同一 agent 运行时核心
- 分层安全模型：allow/ask/deny 权限规则、工作区信任、fail-closed shell 沙箱
- 支持 Anthropic、OpenAI-compatible、Gemini 与本地模型的 profile 配置
- 持久会话、文件检查点、/rewind 回滚与 Git worktree 隔离的子 agent

## 适用场景

- 在陌生代码库中询问某个功能的实现位置与调用流程
- 让 agent 做多文件修改并在 CI 或脚本中通过 JSON/NDJSON 输出消费结果
- 通过 MCP 与自定义 skills/hooks 接入自己的工具链
- 基于分层源码学习并定制自己的 agent harness

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: An open-source Agent Harness for configuring and running agents through a CLI, SDK, RPC/ACP, and desktop client.
> L7: Easy Agent (`eagent`) brings model connections, the execution loop, tools, context, permissions, sessions, and exten

## 星数曲线

```mermaid
xychart-beta
    title "ConardLi/easy-agent 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 1029 --> 1033
    line [1031, 1030, 1031, 1030, 1032, 1031, 1032, 1031, 1031]
```

2026-11-19 1,031 → 2026-12-18 1,031（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4d1037ff4dfa` · [字段定义](../../DATASET.md)*
