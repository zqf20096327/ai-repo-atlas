# swapnildahiphale/OpenSRE

⭐ 192 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/swapnildahiphale/OpenSRE) · [官网](https://opensre.in) · 个人维护

**自托管的 AI SRE Agent：自动调查生产事故、定位根因并积累记忆**

面向 SRE/运维团队的自托管事故调查 Agent：默认直连 Anthropic（可选 LiteLLM 代理切换多供应商），以情景记忆（Neo4j 存储）记录历史调查与修复方案，用 Neo4j 知识图谱映射服务依赖与影响范围，并提供 51 个生产技能接入 Datadog、Grafana、PagerDuty、Elasticsearch、Kubernetes、AWS 等工具。提供 Web 控制台、Slack/Teams 机器人入口，支持 Entra SSO 与 EKS/Kind 集群端到端故障注入测试。要求 Docker Desktop 运行，本地 dev 模式为明文 HTTP、无沙箱隔离，仅限 localhost 使用，对外暴露前需按 SECURITY.md 加固。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 个生产技能集成 Datadog/Grafana/PagerDuty/K8s/AWS 等工具
- Neo4j 情景记忆与知识图谱（服务拓扑、依赖遍历、影响半径）
- Web 控制台 + Slack/Teams 集成调查入口
- EKS/Kind 端到端故障注入测试命令

## 适用场景

- 自动调查生产事故并输出根因分析
- 在 3 点钟类似事故复发时复用历史修复方案
- 从 Slack/Teams 直接发起事故调查
- 用故障注入测试验证 Agent 的诊断能力

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: OpenSRE is an open-source AI SRE agent that automatically investigates production incidents, finds root causes, and
> L65: |**Multi-provider LLM**|Direct Anthropic by default; optional LiteLLM for OpenAI, Gemini, and more|
> L162: - **Claude Agent SDK** — Agent orchestration (root investigator → specialist subagents)

## 星数曲线

```mermaid
xychart-beta
    title "swapnildahiphale/OpenSRE 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-23"]
    y-axis "stars" 183 --> 193
    line [184, 185, 186, 187, 188, 189, 190, 191, 192, 192]
```

2026-11-24 184 → 2026-12-23 192（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e8d4b6cdac74` · [字段定义](../../DATASET.md)*
