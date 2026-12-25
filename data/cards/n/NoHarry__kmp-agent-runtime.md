# NoHarry/kmp-agent-runtime

⭐ 17 · Kotlin · MIT · 推送 2026-12-21 · [GitHub](https://github.com/NoHarry/kmp-agent-runtime) · 个人维护

**面向 Android 与 JVM 的可嵌入 agent 运行时**

以 Kotlin 编写的可嵌入 agent harness，在宿主应用进程内运行完整 agent 循环：提供沙箱化虚拟文件工作区、本地函数工具与远程 MCP 服务器工具、按需加载的技能、子 agent 委托、工具调用前后的钩子与策略引擎，以及基于 SQLite 的持久会话。模型由调用方自备，核心支持 OpenAI 与 Anthropic 兼容协议。通过 Maven Central 分发多个模块，含可选的 A2A、ACP、沙箱 JS 执行与无障碍屏幕操作模块；app server 部分整体标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 在设备端运行完整 agent 循环，支持流式、思考、提示缓存与重试/预算/对话压缩
- 沙箱化虚拟文件系统：仅挂载的目录可被 agent 访问
- 内置 MCP 客户端（Streamable HTTP）、技能按需加载与子 agent 委托
- 可选模块覆盖 A2A 0.3/1.0 客户端、ACP 服务、沙箱 JavaScript 与无障碍屏幕操作

## 适用场景

- 在 Android 应用内嵌一个带工具调用与持久会话的 agent
- 让 agent 通过 MCP 服务器与本地 Kotlin 函数工具协作完成任务
- 通过 A2A 将本地 agent 暴露为端点或委托任务给远程 agent
- 在 JVM 服务端或桌面工具中构建带钩子与策略控制的 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **An embeddable agent runtime (an agent harness) for Android and the JVM.** It runs a full agent loop inside your
> L22: - **Tools.** Plain Kotlin functions (`functionTools`), any `ToolProvider`, and remote MCP servers over Streamable H
> L88: |`agent-runtime`|The runtime and host facade (plain JVM): `AgentRuntimeBuilder`, OpenAI- and Anthropic-compatible m

## 星数曲线

```mermaid
xychart-beta
    title "NoHarry/kmp-agent-runtime 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-20 17 → 2026-12-25 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `43fbd0c3243d` · [字段定义](../../DATASET.md)*
