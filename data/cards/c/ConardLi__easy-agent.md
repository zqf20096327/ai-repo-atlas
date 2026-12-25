# ConardLi/easy-agent

⭐ 1,031 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ConardLi/easy-agent) · 个人维护 · 中文 README

**面向开发者的终端 coding agent：在权限与沙箱约束下读写代码**

一个开源 Agent Harness（命令 eagent），把模型连接、执行循环、工具、上下文、权限、会话与扩展整合进一个运行时，可通过终端、脚本（-p 无头输出）、会话 SDK、JSON-RPC/ACP 协议与桌面客户端使用。默认 Agent 能探索代码、编辑文件、运行命令，受 allow/ask/deny 权限规则、工作区信任与可选 OS 级沙箱（macOS Seatbelt/Linux bubblewrap）约束。依赖 Node.js 22+，通过 npm 全局包或 macOS/Linux 安装脚本分发，支持 Anthropic、OpenAI 兼容、Gemini 与本地模型的 profile 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权限规则、Plan/Auto 模式、工作区信任与 fail-closed OS 沙箱的安全分层
- MCP、skills、hooks、plugins、sub-agents 与 Agent Teams 等扩展体系
- SDK/RPC/ACP 多接口：可嵌入应用、对接 Zed 与 JetBrains 编辑器
- 会话持久化、文件检查点与 /rewind 撤销

## 适用场景

- 在不熟悉的代码库中让 Agent 定位与解释代码流程
- 让 Agent 做多文件修改并用 diff 检查、rewind 回退
- 在 CI 或 shell 脚本中无头运行 agent 处理构建与测试修复
- 基于 Harness SDK 构建或定制自己的 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Easy Agent (`eagent`) brings model connections, the execution loop, tools, context, permissions, sessions, and exten
> L16: - Find your way around an unfamiliar codebase: ask where something is handled, how a flow works, or what a change w
> L3: An open-source Agent Harness for configuring and running agents through a CLI, SDK, RPC/ACP, and desktop client.

## 星数曲线

```mermaid
xychart-beta
    title "ConardLi/easy-agent 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1029 --> 1033
    line [1030, 1031, 1030, 1032, 1031, 1032, 1031, 1032, 1031, 1032, 1031, 1031]
```

2026-11-26 1,030 → 2026-12-25 1,031（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bf7535902b84` · [字段定义](../../DATASET.md)*
