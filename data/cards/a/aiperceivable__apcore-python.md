# aiperceivable/apcore-python

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/aiperceivable/apcore-python) · [官网](https://aipartnerup.com/) · 组织维护

**面向 AI/代码调用方的 schema 驱动 Python 模块开发框架**

apcore 提供 schema 驱动的模块开发框架：用 Pydantic 或 JSON Schema 定义模块输入输出契约，经 @module 装饰器或 YAML 绑定注册，调用时执行包含 ACL、审批门、校验、中间件的流水线。内置可观测性（tracing、metrics、结构化日志）、熔断器、异步任务管理与 Prometheus/K8s 集成端点。SchemaExporter 可导出 MCP、OpenAI、Anthropic 格式；与 TypeScript、Rust SDK 共享跨语言契约。注：本仓库已停止维护，开发迁移至 apstack/apcore 单体仓库。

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

- schema 驱动模块 + ACL/审批/审计的治理式执行流水线
- SchemaExporter 导出 MCP、OpenAI、Anthropic 格式
- tracing/metrics/结构化日志与 Prometheus /metrics 端点
- Python/TypeScript/Rust 三 SDK 跨语言一致性契约

## 适用场景

- 将内部函数封装为可供 AI agent 调用的受控模块
- 为 agent 调用链加访问控制、审批门与调用深度限制
- 通过 Prometheus 端点监控模块调用量与错误率

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L25: A governed runtime for agent-callable capabilities — schema, ACL, approval, and audit enforced at every call.
> L27: **apcore** is an AI-Perceivable module standard that makes every interface naturally perceivable and understandable

## 星数曲线

```mermaid
xychart-beta
    title "aiperceivable/apcore-python 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `119e299c8ae8` · [字段定义](../../DATASET.md)*
