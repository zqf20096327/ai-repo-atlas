# Azure/kars

⭐ 49 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Azure/kars) · 组织维护

**在 Kubernetes 上安全运行 AI agent 的参考实现栈**

微软 Azure Cloud Native 团队发布的开源参考实现：每个 agent 运行在独立加固沙箱 pod 中，agent 进程不持有任何凭据，所有出站调用经由同 pod 内的 Rust 推理路由器完成身份代理、内容安全过滤、令牌预算、L7 出站白名单与哈希链审计；跨框架 agent 间通过 Signal 协议做端到端加密通信。提供同一套 KarsSandbox CRD 下的三种运行方式（本地 kind、Docker 单容器、AKS），面向需要在生产环境约束 agent 权限与网络的平台/安全团队。README 声明其为非官方支持产品的参考实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每 agent 独立沙箱 + 零凭据设计，Rust 路由器集中代理与管控所有外部调用
- AgentMesh 跨框架端到端加密（Signal 协议，X3DH + Double Ratchet），中继只见密文
- 治理以声明式 Kubernetes 资源表达（策略 CRD、EgressApproval、审计日志）
- 同一 CRD 覆盖本地 kind / Docker / AKS 三种运行目标

## 适用场景

- 在生产集群中限制 agent 的凭据暴露面与网络出口
- 安全团队以 YAML 审批 agent 的工具白名单与速率限制
- 在本地复现生产 pod 形态做 agent 开发调试

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **The secure, Kubernetes-native runtime for AI agents: one hardened sandbox per agent, zero credentials in the agent
> L34: kars runs agents with the same operational discipline as the rest of your services:
> L79: - **Pluggable backends.** GitHub Copilot, Azure AI Foundry, Azure OpenAI, and GitHub Models. Switch with a one-fiel

## 星数曲线

```mermaid
xychart-beta
    title "Azure/kars 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 41 --> 50
    line [42, 43, 44, 45, 46, 47, 46, 47, 49, 49]
```

2026-11-02 42 → 2026-12-05 49（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `73ca0021fb37` · [字段定义](../../DATASET.md)*
