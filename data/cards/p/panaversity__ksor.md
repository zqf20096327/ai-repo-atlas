# panaversity/ksor

⭐ 236 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/panaversity/ksor) · [官网](https://ksor.panaversity.org/) · 组织维护

**为企业与教育机构构建 AI 代理可用的受治理知识源 SDK**

KSoR 是一个开源 SDK/脚手架，用于把组织的政策、规则、课程、评分标准等权威知识集中为一份受治理的记录：知识以 Markdown 编写，经审批后才发布到人类与 AI 代理可读的表面（llms.txt、markdown 等），草稿文档不会暴露给代理；后续可接 Postgres 与 embedding key 让代理直接查询并引用出处。面向企业与教育机构的代理系统建设者。运行需 Node 24+，用 npx/pnpm/bunx 初始化项目，支持与 Claude Code、Cursor、Copilot 等编码代理配合工作。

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

- 一份权威记录+一个治理边界+多个开放投射的框架结构
- 草稿文档经人工审批后才进入代理可读表面，未批准即拒答
- 知识以纯 Markdown 编写，附带 AGENTS.md 供编码代理协作
- 可选 Postgres+embedding 使 AI 代理直接查询并标注出处

## 适用场景

- 为企业代理提供统一、经审批的政策与流程知识源
- 教育机构为 AI 助教/辅导代理提供统一课程与评分标准
- 控制代理只能从批准版本的知识中检索并引用出处

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L60: > **KSoR is an open knowledge infrastructure framework that makes governed knowledge usable by people, AI agents, a
> L145: **Later, when you want AI agents to query your knowledge directly**, you add
> L137: **Next, open the project in the coding agent you already use** (Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "panaversity/ksor 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28"]
    y-axis "stars" 225 --> 239
    line [235, 236, 226, 235, 236, 237, 238, 237, 236, 236]
```

2026-11-21 235 → 2026-12-28 236（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ec7da5e06864` · [字段定义](../../DATASET.md)*
