# not-sekiun/Consortium

⭐ 337 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/not-sekiun/Consortium) · [官网](https://not-sekiun.github.io/Consortium/) · 个人维护

**为操作者提供多端协作 C2 框架与 agentic 控制工具**

Consortium 是一个语言与网络协议均不绑定的命令与控制（C2）框架，采用模块化 listener-agent 架构，内置监听器与 agent 并支持以 Python 或任意语言经 gRPC 构建自定义组件。它提供 agentic harness（含 LLM provider 配置、权限策略、审批提示与审计日志）、多人多服务器异步协作（RBAC 会话权限）、REST/WebSocket API 与插件、事件钩子扩展机制。当前处于 alpha 阶段，可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agentic harness 支持 human-in-the-loop 控制：LLM provider 配置、权限策略、审批提示、审计日志
- 异步多人/多服务器协作，多客户端共享 agent 会话并经 RBAC 控权
- listener-agent 模块化设计，支持 Python 原生及任意语言经 gRPC 的自定义组件
- 对外提供 REST API、WebSocket 事件 API 与 consortium.api Python 客户端

## 适用场景

- 红队协作中多人共享同一服务器的 agent 会话
- 通过 agentic harness 以人工审批方式驱动 C2 操作
- 用 Python 或 gRPC 编写自定义 listener 与 agent

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Collaborative, extensible, language-and-protocol agnostic C2 framework built for the agentic era.
> L32: Consortium is a _programming language agnostic_ and _networking protocol agnostic_
> L44: - **Agentic harness with human-in-the-loop control**: Drive operations through the

## 星数曲线

```mermaid
xychart-beta
    title "not-sekiun/Consortium 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 335 --> 338
    line [336, 337, 337]
```

2026-12-31 336 → 2027-01-02 337（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d7a5e7e91c09` · [字段定义](../../DATASET.md)*
