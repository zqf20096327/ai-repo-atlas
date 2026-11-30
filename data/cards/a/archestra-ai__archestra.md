# archestra-ai/archestra

⭐ 4,465 · TypeScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/archestra-ai/archestra) · [官网](https://Archestra.AI) · 组织维护

**企业 AI 平台：网关、MCP 注册表与编排加护栏**

面向企业的 AI 平台，提供统一入口 URL 供用户或 agent 访问。核心机制包括：支持多提供商的 LLM 网关（含费用限额、虚拟 API key、动态模型路由）、带 OAuth 的 MCP 网关、A2A 网关、私有 MCP 注册表、带 Kubernetes operator 的 MCP 编排器、agent 运行时（定时/邮件/webhook 触发、子 agent 委派、沙箱代码执行）与 RAG 知识库。安全机制含 SSO/RBAC、确定性护栏与 OpenTelemetry/Prometheus 可观测性。通过 Docker 镜像分发，支持 Helm/Kubernetes 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 网关支持多提供商，含费用限额、虚拟 API key 与动态模型路由
- MCP 网关支持 OAuth + On-Behalf-Of，工具以用户身份运行
- 私有 MCP 注册表与带 K8s operator 的 MCP 编排器
- SSO/RBAC、确定性护栏、OpenTelemetry/Prometheus 可观测性

## 适用场景

- 企业内部部署统一 LLM 网关，管理多提供商的访问与费用
- 团队通过私有 MCP 注册表发布与管理自有工具
- 为非技术员工提供带项目与聊天前端支持的内部 AI 助手
- 为已有单租户 agent 提供迁移方案

## 场景标签

`模型网关` `AI 助手` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L35: - 🚪 **LLM gateway** for any provider
> L40: - 🔌 **MCP gateway** with OAuth + On-Behalf-Of
> L45: - 🎼 **MCP orchestrator** with a

## 星数曲线

```mermaid
xychart-beta
    title "archestra-ai/archestra 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 4393 --> 4471
    line [4411, 4416, 4419, 4421, 4423, 4399, 4435, 4437, 4438, 4439, 4443, 4445, 4444, 4445, 4448, 4450, 4449, 4451, 4453, 4456, 4459, 4462, 4463, 4465, 4465]
```

2026-10-28 4,411 → 2026-11-30 4,465（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c7884d06ab54` · [字段定义](../../DATASET.md)*
