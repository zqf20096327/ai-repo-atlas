# apstack/apcore

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/apstack/apcore) · [官网](https://www.apstack.org/products/apcore/) · 组织维护

**供 agent 与代码调用的应用能力治理微框架**

面向应用开发者与 agent 开发者的可嵌入微框架：应用能力以带 description、input/output_schema（JSON Schema Draft 2020-12）的模块形式声明，调用前经标准策略校验，运行时执行 ACL 规则、审批门、调用深度与循环守卫，并产出 W3C trace、指标、敏感字段脱敏与审计轨迹等证据。协议规范、JSON Schema、跨语言一致性测试与三个 SDK（Python/TypeScript/Rust）分开发布；apcore-kit 附带 MCP、A2A、CLI 适配器及 FastAPI/Django/Flask 等框架集成。单一无治理需求的脚本场景 README 明确建议直接用协议 SDK。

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

- 模块契约：description + JSON Schema 输入输出校验，执行前检查
- 运行时治理：ACL、审批门、调用深度/循环守卫
- 证据与恢复：W3C trace、指标、x-sensitive 脱敏、审计轨迹、含 retryable/ai_guidance 的结构化错误
- apcore-kit 提供 MCP/A2A/CLI 适配器与 7 个 Web 框架集成

## 适用场景

- 同一业务能力被代码、HTTP、CLI、MCP、A2A 多处调用时保持一致的校验与审批
- 为 agent 调用应用操作配置权限与审批流
- 为 AI 调用留存可追溯的审计记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: > An embeddable microframework for application capabilities that agents and code can call.
> L14: **MCP tells an agent what it *can* call. apcore decides whether *this* call — with these arguments, by this identit
> L48: |**Runtime governance**|Behavioral flags, configured ACL rules, approval gates, and call-depth and cycle guards.|AC

## 星数曲线

```mermaid
xychart-beta
    title "apstack/apcore 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-17"]
    y-axis "stars" 25 --> 43
    line [26, 34, 38, 42, 40, 40]
```

2026-12-02 26 → 2026-12-17 40（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1fb849823c66` · [字段定义](../../DATASET.md)*
