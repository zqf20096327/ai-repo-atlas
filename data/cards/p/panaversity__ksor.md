# panaversity/ksor

⭐ 236 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/panaversity/ksor) · [官网](https://ksor.panaversity.org/) · 组织维护

**给企业与教育机构构建 AI agent 可用的治理型权威知识系统的 SDK**

KSoR 是一个开源 SDK，用于为组织构建单一权威、带治理边界的知识记录：知识以 Markdown 书写，经人工审批后发布到人类与 AI agent 可读的多种面（llms.txt、markdown、Postgres+嵌入检索、MCP 服务）。脚手架生成含网站、CI 与 AGENTS.md 的完整项目；draft 文档在审批前对 agent 不可见，系统支持按受众、生效日期与拒绝规则治理。面向企业与教育机构的 agent 系统建设者，需 Node 24+；agent 查询需自备 Postgres 与嵌入 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 写知识，审批制发布：draft 文档在人工批准前对 agent 不可见
- npx/pnpm/bunx 脚手架生成含网站、CI 工作流与 AGENTS.md 的完整项目
- 支持发布到多面：llms.txt、markdown、Postgres+嵌入检索（pnpm provision/refresh/serve）
- 支持按受众、生效日期、下架与拒绝（abstention）规则治理知识

## 适用场景

- 企业把政策、流程、标准做成 agent 可引用的单一权威来源
- 教育机构为 AI 助教与出题 agent 统一管理课程与评分规则
- 让 coding agent 从自有文档回答并标注出处文档

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L60: > **KSoR is an open knowledge infrastructure framework that makes governed knowledge usable by people, AI agents, a
> L145: **Later, when you want AI agents to query your knowledge directly**, you add
> L147: `pnpm provision` once, `pnpm refresh` to publish, and `pnpm serve`. The full

## 星数曲线

```mermaid
xychart-beta
    title "panaversity/ksor 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 225 --> 239
    line [235, 236, 226, 235, 236, 237, 238, 237, 236]
```

2026-11-17 235 → 2026-12-24 236（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d64dce6263ad` · [字段定义](../../DATASET.md)*
