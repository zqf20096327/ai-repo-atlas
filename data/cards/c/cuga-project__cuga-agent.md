# cuga-project/cuga-agent

⭐ 1,222 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/cuga-project/cuga-agent) · [官网](https://cuga.dev) · 组织维护 · 中文 README

**企业级通用 agent 编排框架：把业务请求转化为应用/API 操作**

CUGA 是面向企业的通用 agent harness，将业务请求转化为跨应用、API 和文档的动作。核心机制：通过 MCP/OpenAPI/Python 工具接入能力，UI 中配置执行策略（五种策略类型，含 Intent Guard、Tool Approval、ToolGuard）后再发布 agent 版本；支持 CugaSupervisor 多 agent 协调、SKILL.md 技能复用、事件服务定时/触发运行，以及基于 Evolve 的记忆检索。支持私有云/离线部署、OpenAI 兼容私有推理端点、OIDC 访问控制和 Kubernetes Helm 部署；记忆的持久化保留需要 PostgreSQL 与 Evolve 后端。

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

- 五种策略类型（Intent Guard/Playbook/Tool Approval/Tool Guide/Output Formatter）实现执行控制
- 支持 MCP 服务器、OpenAPI 服务与 Python 工具接入
- CugaSupervisor 多 agent 编排与 SKILL.md 可复用技能
- 事件服务支持定时、webhook 和应用事件触发，带 Events Studio 运行历史

## 适用场景

- 在企业内网/私有云中部署策略可控的自动化 agent
- 为 CRM/文档检索等业务流程配置工具审批与护栏
- 通过事件服务把周期性请求固化为定时工作流
- 用 CugaSupervisor 协调多个专项 agent 完成跨应用操作

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The enterprise agent harness for sovereign, policy-controlled automation.**
> L7: CUGA turns business requests into actions across your applications, APIs, and documents. Deploy in your private clou
> L110: |**Multi-agent coordination**|Give specialists focused tools and instructions, then route work through CugaSupervi

## 星数曲线

```mermaid
xychart-beta
    title "cuga-project/cuga-agent 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1195 --> 1224
    line [1197, 1198, 1200, 1202, 1203, 1204, 1208, 1210, 1211, 1213, 1217, 1218, 1217, 1220, 1221, 1222, 1222]
```

2026-11-25 1,197 → 2026-12-24 1,222（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `98d086c0eeb6` · [字段定义](../../DATASET.md)*
