# norviq-dev/norviq

⭐ 28 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/norviq-dev/norviq) · [官网](https://norviq.dev) · 组织维护

**Kubernetes 上 LLM Agent 工具调用的运行时策略执行平台**

作为策略执行点（PEP）置于 Agent 推理循环与工具之间：每次工具调用先经 SDK 或注入的 sidecar 送至 /evaluate，按绑定工作负载 Kubernetes/SPIFFE 身份的 OPA/Rego 策略返回 allow/block/escalate/audit。提供 LangChain/LangGraph/CrewAI/AutoGen/Semantic Kernel 的 SDK 适配器、MCP 代理防火墙、CRD 与 Helm chart、控制台 UI、红队测试套件及 MITRE ATLAS/OWASP LLM Top-10 合规映射。不处于工具的网络路径，绕过询问的调用不被判定。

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

- 每次工具调用经 OPA/Rego 按身份判定 allow/block/escalate/audit
- 提供 LangChain/LangGraph/CrewAI/AutoGen/Semantic Kernel SDK 适配器与零改动 sidecar 注入
- MCP 动作防火墙以 stdio 代理在本地扫描工具定义并做内容哈希钉扎
- 内置红队测试（prompt 注入、编码逃逸、SQLi、PII 外传）与合规映射

## 适用场景

- 在集群内为 Agent 的数据库/shell/邮件等工具调用加策略门控
- 不装 Kubernetes 时先用 MCP 防火墙在笔记本上体验门控效果
- 以 audit 模式先行观测策略再切为 block 强制
- 按 MITRE ATLAS / OWASP LLM Top-10 生成强制策略做合规整改

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Runtime policy enforcement for LLM agent tool calls on Kubernetes.**
> L16: Norviq is a policy enforcement point (PEP) that sits between an AI agent's reasoning loop and the
> L130: - The SDK adapters for agent frameworks, and the MCP proxy that gates MCP servers at discovery and at

## 星数曲线

```mermaid
xychart-beta
    title "norviq-dev/norviq 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-14", "2026-12-18", "2026-12-24"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 28, 28]
```

2026-11-25 27 → 2026-12-24 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `52d1abaaa785` · [字段定义](../../DATASET.md)*
