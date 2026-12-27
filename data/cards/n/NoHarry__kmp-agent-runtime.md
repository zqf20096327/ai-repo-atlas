# NoHarry/kmp-agent-runtime

⭐ 17 · Kotlin · MIT · 推送 2026-12-21 · [GitHub](https://github.com/NoHarry/kmp-agent-runtime) · 个人维护 · 中文 README

**嵌入 Android/JVM/iOS 应用的 Kotlin agent 运行时**

以 Kotlin Multiplatform 库形式发布的可嵌入 agent harness，在应用进程内运行协程原生的 agent loop：提供 .flog 持久会话存储（无 SQLite）、沙箱虚拟工作区、MCP 工具接入、skills、subagents 与 Swarm 协调、审批策略、上下文压缩与流式模型适配器。分 4 个 Maven Central 模块发布，支持 BYO model 的 9 种线协议与 40+ 厂商定义。要求 Kotlin 2.4+、JDK 17、Android minSdk 26；1.0.0 版本当前为 SNAPSHOT，需本地发布或 includeBuild 消费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 协程原生 agent loop 与 .flog 崩溃可恢复会话存储（零 SQLite、零 cinterop）
- 9 种模型线协议适配（OpenAI/Anthropic/Google/Vertex/Azure/Codex/Bedrock 等）与 40+ 内置厂商定义
- MCP 工具、subagents/Swarm、审批策略与上下文溢出自动压缩重试
- 16 个 Maven Central 构件，覆盖 JVM/Android/iOS 目标

## 适用场景

- 在 Android 应用内嵌入端侧 agent 运行时并接入自有模型
- 为 JVM 服务构建带 MCP 工具与审批策略的 agent 循环
- 基于 thin-client JSON-RPC 协议开发远程/终端 UI 客户端

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: **An embeddable Kotlin Multiplatform agent runtime (agent harness) for JVM, Android, and iOS.** It runs a full
> L13: cinterops, a sandboxed virtual workspace, first-party and remote MCP tools, skills, subagents and swarms, approval
> L23: - **Ring-2 capability kit, model adapters & App Server (`:agent-kit`).** 9 wire protocols (OpenAI Chat & Responses,

## 星数曲线

```mermaid
xychart-beta
    title "NoHarry/kmp-agent-runtime 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-20 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `450a573fea5b` · [字段定义](../../DATASET.md)*
