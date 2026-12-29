# Mithlesh04/kavach

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Mithlesh04/kavach) · [官网](https://kavachlang.com/) · 个人维护

**为 AI agent 场景设计的带能力检查的编程语言**

Kavach 是一门编译到本机代码的编程语言，定位为方便 AI 编写、运行快速且对 agent 安全。核心机制：每个函数与 agent 在签名中声明可触碰的资源（文件、网络、AI、支付），由编译器强制检查；语言层面内置 agent 护栏（限额、人工审批、审计日志）、require/ensure 契约与基于类型自动生成的测试。提供 kavach CLI（run/build/test/query/mcp）、VS Code 扩展与浏览器 playground。1.0 版覆盖 Windows/Linux x86-64，agents 等较新部分仍为实验性，macOS 无预编译版本需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 函数与 agent 在签名中声明能力（网络/文件/AI/支付），编译器强制检查
- 语言内置 agent 护栏：限额、人工审批、审计日志
- kavach test 从类型与契约生成测试数据并 faking 外部系统
- 通过 kavach mcp 接入任意 AI 助手，llms.txt 约 1,350 tokens 描述语言

## 适用场景

- 编写会执行真实操作（转账、改数据、发消息）的 AI agent 并加护栏
- 需要编译型语言对 agent 权限做编译期约束的项目
- 让 AI 助手通过 MCP 与编译器交互以减少 token 消耗

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L4: > A programming language that is **easy to write, fast to run, and safe for AI agents.**
> L19: - **Capabilities in the signature:** every function and agent declares what it can touch (network, files, AI, payme
> L20: - **Agents with guardrails:** limits, human approvals and audit logs are part of the language.

## 星数曲线

```mermaid
xychart-beta
    title "Mithlesh04/kavach 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-19", "2026-12-29"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-11-30 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `22b29a5987cb` · [字段定义](../../DATASET.md)*
