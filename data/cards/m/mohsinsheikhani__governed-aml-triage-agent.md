# mohsinsheikhani/governed-aml-triage-agent

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mohsinsheikhani/governed-aml-triage-agent) · 个人维护

**给银行合规团队的 AML 告警分诊 AI agent，人审把关**

为反洗钱告警一阶调查生成初稿评审的治理型 AI agent：LangGraph 图在 Amazon Bedrock AgentCore Runtime 上运行，经 LiteLLM 网关调用 Claude，Presidio 在提示离开前掩蔽 PII，OpenFGA 做访问检查，Temporal 承载带人工审批的持久工作流，Postgres+pgvector 做政策 RAG。配套 kill switch、工具分级、决策日志与花费限额。数据为虚构 UAE 银行的合成数据；无登录鉴权、无 HTTPS、尚无评估套件，定位为演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人工审批闭环：agent 只出建议稿，关单需四级审批（four eyes）
- LiteLLM 唯一模型通道：虚拟密钥、预算限额、no-tools 守卫与 Presidio PII 掩蔽均 fail closed
- OpenFGA 访问检查失败即拒绝，全部决策落审计日志并导出 S3 Object Lock
- kill switch 一条命令暂停工作流并封锁虚拟密钥

## 适用场景

- 作为参考架构演示银行如何在 LLM 栈上叠加数据驻留、审批与审计控制层
- 在合成 AML 告警数据上复现端到端分诊流程
- 研究 agentic 系统的治理机制（访问控制、花费限额、审计归档）

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: An AI agent that writes the first review of an anti-money-laundering (AML) transaction monitoring alert for
> L5: The agent recommends; it does not decide. Closing an alert waits for a second person to approve it.
> L8: OpenFGA for access checks, LiteLLM as the model gateway with Presidio PII masking, Postgres with pgvector for policy

## 星数曲线

```mermaid
xychart-beta
    title "mohsinsheikhani/governed-aml-triage-agent 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `365c9feeacd7` · [字段定义](../../DATASET.md)*
