# apstack/apcore

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/apstack/apcore) · [官网](https://www.apstack.org/products/apcore/) · 组织维护

**AI 可感知的跨语言模块治理标准库**

apcore 是可嵌入的跨语言标准库，为应用能力提供 schema 强制的模块接口，使 agent 与代码可调用同一套操作。每个模块声明 JSON Schema 输入输出契约，执行前校验；运行时治理包含 Authorizer 授权、审批门、CallBudget 与调用链守卫；提供 W3C trace、敏感信息脱敏与审计 sink 留存调用证据。本仓库含协议规范、JSON Schema、一致性测试夹具，并提供 Python/TypeScript/Rust 三个 SDK；MCP/A2A/CLI 适配器经 apcore-kit 分发。适用于同一能力被代码、HTTP、CLI、MCP 多处调用且需一致校验与审计的场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON Schema Draft 2020-12 输入输出契约，执行前强制校验
- 两阶段 Authorizer（YAML ACL）、审批门与 CallBudget 治理机制
- W3C trace 传播、x-sensitive 脱敏与两阶段 AuditSink 审计
- Python/TypeScript/Rust 三 SDK，MCP/A2A/CLI 适配器经 apcore-kit 提供

## 适用场景

- 同一应用能力被 agent、API 和 CLI 多处调用时统一校验与授权
- 为 agent 调用添加审批流与审计留痕
- 以一致权限规则治理多个 MCP/A2A 接入面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: > An embeddable, cross-language standard library for application capabilities that agents and code can call.
> L14: **MCP tells an agent what it *can* call. apcore decides whether *this* call — with these arguments, by this identit
> L33: This repository contains the protocol specification, JSON Schemas, cross-language conformance fixtures, and three i

## 星数曲线

```mermaid
xychart-beta
    title "apstack/apcore 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 23 --> 60
    line [26, 34, 38, 42, 40, 39, 42, 45, 47, 48, 52, 56, 57, 57]
```

2026-12-02 26 → 2026-12-30 57（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `31c7dd0e79f7` · [字段定义](../../DATASET.md)*
