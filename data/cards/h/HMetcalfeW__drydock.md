# HMetcalfeW/drydock

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/HMetcalfeW/drydock) · 个人维护

**本地 Kubernetes 沙箱一键搭建安全云原生 AI agent 栈**

drydock 用 OpenTofu 创建本地 kind 集群，运行 kagent 与 Agent Substrate 的 gVisor 沙箱，agentgateway 作为唯一 OpenAI 兼容推理端点。编排网关在单一 HTTPS 源上提供 MCP 与 A2A，校验短-lived 凭据，agent 模型调用经出口代理注入 provider key，密钥不进入沙箱。默认 mock LLM 无需 API key 即可运行；`make up` 一键搭建、`make task` 发送任务、`make down` 销毁集群。资源以单一 Helm chart 安装。适用于在本地搭建带沙箱隔离与审计规则的 agent 运行环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- make up 一键创建 kind 集群：kagent + gVisor 沙箱 + agentgateway
- 编排网关单 HTTPS 源服务 MCP 与 A2A，短-lived 凭据认证
- 沙箱出口代理注入 provider key，密钥不进入沙箱
- 推理 profile：mock/anthropic/bedrock/openrouter 可切换

## 适用场景

- 本地沙箱环境运行与调试 AI agent
- 通过 MCP 把本地 agent 接入 Claude Code 或 Codex
- 运行 GitHub issue 分诊、安全审查/审计类 agent 试点

## 场景标签

 · 领域:AI 基础设施/agent 运行环境

## 证据(README 行号)

> L5:  Start a local Kubernetes sandbox for AI agents with <code>make up</code>.
> L13: The cluster runs kagent with Agent Substrate's gVisor sandboxes.
> L14: agentgateway is the single OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "HMetcalfeW/drydock 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `738e47ecbef5` · [字段定义](../../DATASET.md)*
