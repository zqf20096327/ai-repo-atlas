# panaversity/ksor

⭐ 236 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/panaversity/ksor) · [官网](https://ksor.panaversity.org/) · 组织维护

**给企业和教育机构构建人与 AI agent 共用的治理型权威知识系统的 SDK**

KSoR 是一个开源 SDK，用于搭建有治理边界的权威知识记录（Knowledge System of Record）：以 Markdown 维护知识条目，经人工审批后发布到面向人、网站与 AI agent 的多种投影（llms.txt、markdown 等），未审批的 draft 不进入任何机器可读表面。支持配置 Postgres 与 embedding key 后让 agent 直接查询，并附带 MCP 相关主题与 AGENTS.md 供编码 agent 使用。面向企业与教育机构的 agent 系统建设者；需 Node 24+，运行网站本身无需额外系统依赖。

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

- 治理发布机制：草稿未经人工审批不进入任何机器表面
- 同一权威记录的多投影：网站、llms.txt、markdown、agent 查询
- npx init 生成完整项目，含 CI 工作流与 AGENTS.md 编码 agent 规则
- 可选 Postgres + embedding key 路径让 AI agent 直接查询知识

## 适用场景

- 为企业 agent 提供统一的政策、规程、定义等权威知识来源
- 为教育机构维护课程大纲、评分标准等学术权威记录
- 让编码 agent 从自有文档回答并标注出处

## 场景标签

`RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L60: > **KSoR is an open knowledge infrastructure framework that makes governed knowledge usable by people, AI agents, a
> L141: a Postgres database and an embedding API key, then run three commands:
> L142: `pnpm provision` once, `pnpm refresh` to publish, and `pnpm serve`. The full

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `982f9e97baa9` · [字段定义](../../DATASET.md)*
