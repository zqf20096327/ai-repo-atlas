# decionis/docker

⭐ 143 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/decionis/docker) · [官网](https://www.decionis.com) · 组织维护

**给 AI agent 的高风险操作加策略门禁：放行/人工审批/拦截**

在 AI agent 的意图与后果性执行之间插入授权控制面：agent 提出敏感操作（部署基础设施、改生产数据、发包、调用特权 MCP 工具等）时，先按确定性、版本化策略评估，输出 ALLOW/ESCALATE/BLOCK 判定；需人工授权时经 Presence 做可加密验证的审批；每次决策可生成 Ed25519 签名的 Decision Dossier 供本机独立验证。本仓库提供 Docker 集成面：MCP 服务镜像、Docker Desktop 扩展、执行门与 Dev Container Feature。本身不执行下游动作。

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

- 执行前确定性策略评估，输出 ALLOW/ESCALATE/BLOCK 判定
- Presence 支持passkey/可信设备等可验证人工审批
- Ed25519 签名的 Decision Dossier 可本机独立验证
- 提供 MCP 服务镜像、Docker Desktop 扩展与 Dev Container Feature

## 适用场景

- 拦截 agent 对生产基础设施/数据库的高风险变更并转人工审批
- 特权 MCP 工具调用前做授权判定
- 团队在 Dev Container 中为 AI 辅助开发建立统一执行边界
- CI/CD 与发布流程中留存带签名证据的决策记录

## 场景标签

 · 领域:AI 安全与治理/开发工具链

## 证据(README 行号)

> L12: **Deterministic execution authority for AI agents and automated workflows running with Docker.**
> L60: `decionis/docker` is the open integration surface for running and experiencing Decionis in Docker-based developer e
> L66: Run **Decionis Execution Authority** as a containerized MCP service for compatible agent environments and MCP clien

## 星数曲线

```mermaid
xychart-beta
    title "decionis/docker 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 141 --> 145
    line [143, 142, 143, 144, 143, 143]
```

2026-12-02 143 → 2027-01-01 143（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3f8e7c1a13c8` · [字段定义](../../DATASET.md)*
