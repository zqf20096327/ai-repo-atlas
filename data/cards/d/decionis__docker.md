# decionis/docker

⭐ 143 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/decionis/docker) · [官网](https://www.decionis.com) · 组织维护

**给 AI agent 的敏感操作加确定性授权门与人工审批**

该仓库是 Decionis 的 Docker 集成层，在 agent 意图与后果性执行之间建立授权边界：agent 提议敏感操作（如基础设施部署、数据库修改、包发布）时，先按版本化确定性策略评估，返回 ALLOW/ESCALATE/BLOCK 三种裁决。ESCALATE 可经 Presence 请求 passkey 等可验证的人工批准；每次裁决可产出 Ed25519 签名的 Decision Dossier。提供容器化 MCP Server、Docker Desktop 扩展（默认 shadow 模式只记录不拦截）与 Dev Container Feature。本体不执行动作。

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

- 执行前确定性策略评估，输出 ALLOW/ESCALATE/BLOCK 裁决
- Presence 人工审批（passkey/可信设备）与签名 Decision Dossier（Ed25519）
- Docker Desktop 扩展默认 shadow 模式：仅记录决策不拦截
- MCP Server 形式接入兼容 MCP 的 agent 环境

## 适用场景

- 生产部署和基础设施变更前要求人工审批
- 治理 agent 在 CI/CD 和开发容器中的敏感工具调用
- 为受治理决策留存可本机验证的签名证据

## 场景标签

 · 领域:AI 安全/agent 治理基础设施

## 证据(README 行号)

> L66: Run **Decionis Execution Authority** as a containerized MCP service for compatible agent environments and MCP clien
> L12: **Deterministic execution authority for AI agents and automated workflows running with Docker.**
> L14: Decionis adds an explicit authority boundary between an AI agent's intent and consequential execution.

## 星数曲线

```mermaid
xychart-beta
    title "decionis/docker 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-29", "2026-12-16", "2026-12-18"]
    y-axis "stars" 141 --> 149
    line [148, 143, 142, 143]
```

2026-11-19 148 → 2026-12-18 143（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `061f251a6ca2` · [字段定义](../../DATASET.md)*
