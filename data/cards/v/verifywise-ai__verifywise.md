# verifywise-ai/verifywise

⭐ 386 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/verifywise-ai/verifywise) · [官网](https://verifywise.ai) · 组织维护

**面向企业的 AI 治理与 LLM 评测合规平台**

VerifyWise 是一个可本地部署的 AI 治理平台，内置 30 个合规框架（EU AI Act、ISO 42001、NIST AI RMF、SOC 2、GDPR 等），提供仪表盘、供应商与风险登记、模型清单、政策管理、证据中心、事件管理、审批工作流、PDF/DOCX 报告导出等功能，并带完整 LLM Evals 与 LLM Arena。前端 React、后端 Node.js，LLM 评测由 Python EvalServer 处理，需 PostgreSQL，可用 npm（开发）或 Docker/Kubernetes（生产）运行。许可为 VCEL 1.2：个人免费，组织超 60 天评估期需购买许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 30 个合规框架，含 EU AI Act、ISO 42001、NIST AI RMF 的风险与控制映射
- 完整 LLM Evals 与 LLM Arena，由 Python EvalServer 承载
- 支持本地/私有云部署、RBAC、审计日志与自动化 webhook
- AI Advisor 治理建议对话与代码库 AI 生成内容检测模块

## 适用场景

- 企业对照 EU AI Act/ISO 42001 等框架管理合规与审计流程
- 维护公司内部 AI 模型清单、用例与供应商风险台账
- 对 LLM 进行评测并留存证据与报告
- 检测并管控影子 AI 与未登记的 AI agent

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: VerifyWise is a source available AI governance platform designed to help businesses use the power of AI safely and 
> L64:  - Support for EU AI Act, ISO 42001, NIST AI RMF and ISO 27001
> L69:  - Complete LLM Evals and LLM Arena

## 星数曲线

```mermaid
xychart-beta
    title "verifywise-ai/verifywise 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 375 --> 387
    line [376, 377, 379, 380, 379, 381, 382, 383, 382, 383, 384, 385, 386]
```

2026-11-24 376 → 2026-12-23 386（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `420540120bcd` · [字段定义](../../DATASET.md)*
