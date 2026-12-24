# arthurpanhku/DocSentinel

⭐ 94 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arthurpanhku/DocSentinel) · 个人维护

**面向安全团队的 AI SSDLC 文档评估与合规平台**

以证据驱动的 AI SSDLC 控制平面：安全团队提交安全问卷、设计文档或审计报告后，经多格式解析（PDF/Word/Excel/PPT/文本）与 RAG 知识库检索，由六个分阶段 Agent 生成风险分级、合规缺口与整改建议的结构化报告；Agent 输出仅作为提案，经确定性策略校验、审计留痕后须人工审批。架构为 React 控制台 + FastAPI 服务 + MCP/A2A 网关，可接入本地审查流程、CI/CD 与多 Agent 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个 SSDLC 阶段 Agent：需求、设计（STRIDE/DREAD 威胁建模）、开发、测试、部署、运营
- 证据优先策略：AI 摘要不能替代 SARIF、测试报告、SBOM 或来源证明
- RAG 知识库按阶段分区，基于 Chroma 存储、可选 LightRAG 图工件
- MCP 与 A2A 1.0 网关对外部 Agent 开放评估能力但不授予审批权

## 适用场景

- 自动化安全问卷与设计文档的首轮评审与差距分析
- 对 SAST/DAST 报告做分诊、优先级排序并映射到威胁模型
- 上传企业安全政策与标准，做有据可查的合规评估
- 在发布前由人工审批 AI 生成的控制证据与放行决策

## 场景标签

`多智能体` `文档解析` `RAG` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L26: **DocSentinel** is an evidence-driven **AI SSDLC control plane** for security
> L142: Six dedicated AI agents, each with phase-specific skills, prompts, and knowledge base collections. Run individual 
> L151: Submit security questionnaires, design documents, or audit reports. DocSentinel analyzes them using configured LLM

## 星数曲线

```mermaid
xychart-beta
    title "arthurpanhku/DocSentinel 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-24"]
    y-axis "stars" 89 --> 95
    line [90, 92, 93, 94, 94]
```

2026-11-25 90 → 2026-12-24 94（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `bd880ce776b4` · [字段定义](../../DATASET.md)*
