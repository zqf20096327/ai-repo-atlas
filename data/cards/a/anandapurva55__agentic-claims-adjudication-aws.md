# anandapurva55/agentic-claims-adjudication-aws

⭐ 285 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/anandapurva55/agentic-claims-adjudication-aws) · [官网](https://anandapurva55.github.io/agentic-claims-adjudication-aws/) · 个人维护

**面向车险理赔审核员的多 Agent 辅助理赔系统（AWS）**

部署在 AWS 上的全栈车险理赔裁决系统：四个由 Strands Agents 编排的 Agent 运行在 Bedrock 的 Claude 与 Nova 模型上，通过 MCP 做保单与记录查询、RAG 检索保单条款、AgentCore Memory 记住审核员纠正，Bedrock Guardrails 隔离注入指令；规则引擎（非模型）产出赔付建议，每单必由人工做最终决定并留审计记录。前端 React，后端 FastAPI 于 ECS Fargate，用 CDK 部署；README 另提供无 AI 的 GitHub Pages 演示。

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

- Strands Agents 编排四 Agent：Intake、Coverage、Investigator、Adjudicator，各带限定工具
- 确定性规则引擎产出决定与计算，模型仅写备忘录；每单必有人工决定
- QLoRA 微调 Qwen2.5-3B 于 SageMaker，未见措辞集准确率 65%→88%
- 含 Guardrails 注入隔离、MCP 工具接入与 RAG 条款检索（Bedrock Knowledge Bases/S3 Vectors）

## 适用场景

- 车险理赔审核中自动读理赔包并比对保单排除条款
- 需要每单留人工决定与审计痕迹的保险理赔流程
- 多 Agent 加 MCP/RAG/记忆的参考架构搭建

## 场景标签

`RAG` `微调` · 领域:知识与检索

## 证据(README 行号)

> L27: This project helps the adjuster do that. AI agents read the claim and check it against the policy, rules recommend 
> L29: Four agents, orchestrated with **Strands Agents**, run on Claude and Amazon Nova models through **Amazon Bedrock**.
> L113: 8. **Adjudicator.** The deterministic rules engine, written in **Python**, applies the rules in precedence order a

## 星数曲线

```mermaid
xychart-beta
    title "anandapurva55/agentic-claims-adjudication-aws 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 0 --> 311
    line [22, 23, 46, 97, 144, 160, 159, 284, 283, 284, 285, 285]
```

2026-11-25 22 → 2026-12-17 285（+263）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8ef18ed61b24` · [字段定义](../../DATASET.md)*
