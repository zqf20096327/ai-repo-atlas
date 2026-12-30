# anandapurva55/agentic-claims-adjudication-aws

⭐ 282 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/anandapurva55/agentic-claims-adjudication-aws) · [官网](https://anandapurva55.github.io/agentic-claims-adjudication-aws/) · 个人维护

**面向保险理算员的车险理赔多智能体裁定系统（AWS）**

部署在 AWS 上的全栈应用，辅助车险理算员处理理赔：Strands Agents 编排四个各司其职的 agent，经 Amazon Bedrock 运行 Claude 与 Nova 模型，通过 MCP 做记录与保单查询，用 RAG（Bedrock Knowledge Bases/S3 Vectors）检索保单条款，AgentCore Memory 记录理算员的纠偏经验。关键机制：规则引擎而非模型产出赔付决定与金额，每笔理赔必须有人工最终决定；Bedrock Guardrails 扫描注入指令。测试用合成理赔数据，作者声明未覆盖理赔支付、欺诈裁定等场景。前端 React、后端 FastAPI、部署用 CDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四 agent 编排：MCP 工具调用 + RAG 条款检索 + AgentCore 长期记忆
- 确定性规则引擎产出决定与金额，模型仅写 memo
- Bedrock Guardrails 隔离声明文本中的注入指令
- QLoRA 微调 Qwen2.5-3B（SageMaker）与 78 条留出集评测数据

## 适用场景

- 车险理赔中自动读取索赔表单、维修估价单与照片并给出建议
- 保单条款检索与除外责任判定辅助
- 带人工审批与审计追踪的理赔决策流程
- 红队测试与 prompt 攻击防护验证

## 场景标签

`多智能体` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L27: This project helps the adjuster do that. AI agents read the claim and check it against the policy, rules recommend 
> L29: Four agents, orchestrated with **Strands Agents**, run on Claude and Amazon Nova models through **Amazon Bedrock**.
> L113: 8. **Adjudicator.** The deterministic rules engine, written in **Python**, applies the rules in precedence order a

## 星数曲线

```mermaid
xychart-beta
    title "anandapurva55/agentic-claims-adjudication-aws 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 311
    line [23, 46, 97, 144, 160, 159, 284, 283, 284, 285, 284, 283, 282, 283, 282, 282]
```

2026-12-01 23 → 2026-12-30 282（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0924048942d2` · [字段定义](../../DATASET.md)*
