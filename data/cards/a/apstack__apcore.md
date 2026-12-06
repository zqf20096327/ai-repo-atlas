# apstack/apcore

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/apstack/apcore) · [官网](https://www.apstack.org/products/apcore/) · 组织维护

**面向 Agent 与代码调用的模块治理框架：一次定义能力，全程管控调用**

可嵌入的微框架，将应用能力封装为带描述、输入/输出 JSON Schema 与行为注解的模块；运行时在调用经过 apcore 时施加身份、ACL、审批、校验、中间件、执行、结构化错误与追踪上下文。同一能力可由代码直接调用，或通过 MCP、A2A、CLI、HTTP 适配器暴露。仓库含协议规范、JSON Schema、跨语言一致性测试样例及 Python/TypeScript/Rust 三个独立发布的运行时 SDK，Apache 2.0 许可。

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

- 协议无关运行时：身份、ACL、审批门、校验、中间件、审计的十一步调用管线
- 行为注解（readonly/destructive/requires_approval 等）与破坏性模块默认审批门
- 模块 ID 由目录路径派生，Python/TypeScript/Rust 三语言 SDK 保持一致
- MCP/A2A/CLI 适配器与 FastAPI/Django/Express 等 7 个框架集成

## 适用场景

- 让 AI Agent 调用应用能力时统一执行访问控制与人工审批
- 多个调用入口（MCP/CLI/HTTP）共享同一套校验与审计规则
- 为内部 API 增加调用深度限制、循环调用检测与结构化错误

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: > An embeddable microframework for application capabilities that agents and code can call.
> L14: Define a capability with a description, input and output schemas, and behavioral annotations. The protocol-neutral 
> L18: This repository holds the **protocol specification**, JSON Schemas, cross-language conformance fixtures and three i

## 星数曲线

```mermaid
xychart-beta
    title "apstack/apcore 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 25 --> 43
    line [26, 34, 38, 42]
```

2026-12-02 26 → 2026-12-06 42（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6a934fd79a21` · [字段定义](../../DATASET.md)*
