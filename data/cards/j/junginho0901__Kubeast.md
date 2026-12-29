# junginho0901/Kubeast

⭐ 17 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/junginho0901/Kubeast) · [官网](https://junginho0901.github.io/Kubeast/) · 个人维护

**多集群 Kubernetes 管理控制台，内置权限受限的 AI 助手**

Kubeast 提供一个 Web UI 管理跨多个 Kubernetes 集群的资源，覆盖 Workloads、Network、Storage、RBAC、GPU 与 Helm 操作。内置的 LLM 聊天助手可检查、诊断和变更资源，其工具调用在每个用户的权限范围内执行；敏感的密码、密钥与 token 在送达模型前会被掩码。另提供 Alertmanager/Grafana 告警的 AI 调查报告、MCP 服务器外部 agent 接入、哈希链审计日志、终端会话录制，以及默认关闭的仪表盘模块（alpha）。支持 Helm、Docker、安装脚本三种安装方式，界面支持韩文与英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手工具调用在每用户 RBAC 权限内执行
- 密码/密钥/token 在送达模型前掩码
- 通过 MCP 服务器接入外部 AI agent
- 哈希链审计日志与终端会话录制

## 适用场景

- 在一个界面里管理多个 Kubernetes 集群的资源与 Helm 发布
- 让 AI 助手在权限范围内排查 Pod 崩溃与告警原因
- 对写操作与敏感操作做可审计的记录
- 自托管环境接入 OpenAI/Ollama 等模型辅助运维

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Kubeast gives you one web UI for managing Kubernetes resources across clusters. You can work with Workloads, Network
> L13: - Operate clusters through the AI assistant's tool calls with OpenAI, Anthropic, Gemini, Azure OpenAI, Ollama and o

## 星数曲线

```mermaid
xychart-beta
    title "junginho0901/Kubeast 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-27", "2026-12-29"]
    y-axis "stars" 11 --> 18
    line [12, 13, 14, 17, 17]
```

2026-11-30 12 → 2026-12-29 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f600336d74b2` · [字段定义](../../DATASET.md)*
