# decionis/docker

⭐ 144 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/decionis/docker) · [官网](https://www.decionis.com) · 组织维护

**给 AI agent 敏感操作加策略门控与人工审批的 Docker 集成层**

在 AI agent 的意图与后果性执行之间插入明确的权限边界：agent 提出敏感操作（部署基础设施、改生产数据、发包、调用特权 MCP 工具等）时，先按确定性、版本化策略评估，返回 ALLOW/ESCALATE/BLOCK 判定。ESCALATE 可要求经密码学验证的人工审批（passkey/可信设备），每次判定可生成 Ed25519 签名的 Decision Dossier 供本机独立验证。本仓库提供容器化 MCP Server、Docker Desktop 扩展（默认 shadow 模式只记录不拦截）、执行门与 Dev Container Feature 四个组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行前按确定性版本化策略评估，输出 ALLOW/ESCALATE/BLOCK
- ESCALATE 支持密码学可验证的人工审批（passkey、可信设备）
- 每次判定可产出 Ed25519 签名的 Decision Dossier 并可独立验证
- Docker Desktop 扩展默认 shadow 模式：只记录决策不实施拦截

## 适用场景

- 在生产部署、数据库变更等敏感 agent 操作前要求人工审批
- CI/CD 流水线中给 AI 编码 agent 的操作加权限边界
- 团队在 Dev Container 环境中统一治理 AI 辅助开发
- 上线前用 shadow 模式观察 agent 会触发哪些策略动作

## 场景标签

 · 领域:AI 安全/Agent 治理基础设施

## 证据(README 行号)

> L12: **Deterministic execution authority for AI agents and automated workflows running with Docker.**
> L66: Run **Decionis Execution Authority** as a containerized MCP service for compatible agent environments and MCP clien
> L170: Decionis is an **execution-authorization control plane**.

## 星数曲线

```mermaid
xychart-beta
    title "decionis/docker 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 141 --> 149
    line [148, 143, 142, 143, 144, 144]
```

2026-11-25 148 → 2026-12-24 144（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7bde41a70335` · [字段定义](../../DATASET.md)*
