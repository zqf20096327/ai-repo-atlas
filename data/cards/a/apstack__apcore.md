# apstack/apcore

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/apstack/apcore) · [官网](https://www.apstack.org/products/apcore/) · 组织维护

**面向开发者的 AI 可感知模块框架：统一校验与治理 Agent/API 调用**

可嵌入的微框架，用于封装应用能力模块，使 agent 与普通代码能以同一套接口调用。每个模块声明 JSON Schema 描述的输入输出契约，执行前由标准策略校验；运行时提供 ACL 规则、审批门、调用深度与循环防护等治理机制，并产出审计轨迹、W3C trace、指标与敏感字段脱敏。通过适配器（MCP、A2A、CLI）与 HTTP 框架集成（FastAPI/Django/Flask 等）跨调用面复用同一能力。提供 Python/TypeScript/Rust 三套 SDK 及协议规范。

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

- JSON Schema 机器可读契约，执行前后中间件前校验
- 运行时治理：ACL、审批门、调用深度与循环防护
- 审计轨迹、W3C trace、x-sensitive 脱敏与可重试结构化错误
- 多调用面复用：apcore-mcp/apcore-a2a/apcore-cli 及 7 个 HTTP 框架集成

## 适用场景

- agent、HTTP 与 CLI 调用同一应用操作时保持一致的权限与审计规则
- 为 agent 可调用的应用能力配置审批门与 ACL
- 对 agent 调用留存可审计证据并脱敏敏感字段

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: > An embeddable microframework for application capabilities that agents and code can call.
> L14: **MCP tells an agent what it *can* call. apcore decides whether *this* call — with these arguments, by this identit
> L46: |**Runtime governance**|Behavioral flags, configured ACL rules, approval gates, and call-depth and cycle guards.|AC

## 星数曲线

```mermaid
xychart-beta
    title "apstack/apcore 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09"]
    y-axis "stars" 25 --> 43
    line [26, 34, 38, 42, 42]
```

2026-12-02 26 → 2026-12-09 42（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `78b7d7fd6b24` · [字段定义](../../DATASET.md)*
