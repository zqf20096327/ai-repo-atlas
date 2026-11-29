# agentshield-dev/agentshield

⭐ 69 · Go · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/agentshield-dev/agentshield) · [官网](https://agent-shield.dev) · 组织维护

**为 Kubernetes/AWS 安全工程师检测横向移动路径并给出待审批修复**

面向运行 Istio ambient mesh、Cilium、agentgateway（可选 AWS）的集群，将工作负载、身份、网络策略与观测流量汇成一张图存储于 PostgreSQL，检测器识别新增暴露、策略变更、RBAC 绑定等风险并生成带证据的发现。模型调用默认关闭：`--agentic-investigation` 让模型通过只读 MCP 图工具调查信号，仅当引用图中真实事实才成立发现；`--resource-rule-authoring` 起草检测规则并先以影子模式运行。所有修复需人工审批后才应用。项目自称 pre-1.0，API/UI 无鉴权，默认仅绑定本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将工作负载、身份、网络策略与流量遥测汇成单一环境图，每条事实记录来源
- 检测本身不调用模型；模型调查与规则起草均为默认关闭的可选开关
- 模型结论须引用图实际返回的事实与证据方可成为发现，资源变更即失效
- 修复建议经人工准备、审批与验证后才应用

## 适用场景

- 审计集群网络策略变更是否新开了攻击可达路径
- 为 Istio/Cilium/AWS 环境聚合分散的安全配置做统一可视
- 让模型调查可疑通信并要求其给出图内证据
- 在审批门控下自动起草 NetworkPolicy 类修复

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: Agentshield finds evidence-backed lateral-movement paths and risky security changes in Kubernetes environments that 
> L58: Detection itself never calls a model. It runs whenever one of the two model-calling features is enabled, and nothin
> L67: Without either feature you still get discovery, the graph and its change history, telemetry ingestion and rollups, 

## 星数曲线

```mermaid
xychart-beta
    title "agentshield-dev/agentshield 星数(近 13 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 47 --> 71
    line [54, 56, 57, 59, 49, 62, 65, 66, 65, 66, 68, 69, 69]
```

2026-10-27 54 → 2026-11-29 69（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `bbda3f95ce5f` · [字段定义](../../DATASET.md)*
