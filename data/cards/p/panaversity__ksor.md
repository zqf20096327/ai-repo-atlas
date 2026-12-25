# panaversity/ksor

⭐ 236 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/panaversity/ksor) · [官网](https://ksor.panaversity.org/) · 组织维护

**企业与教育机构构建可治理权威知识库的 SDK**

KSoR 是一个用于构建受治理权威知识记录的开源 SDK，定位为企业与教育机构中 AI agent 与人类共同使用的知识源。核心机制：用 Markdown 维护知识条目，经人工审批后发布到面向人与 agent 的多种投影（网站、llms.txt、markdown、MCP/RAG 服务），未审批的 draft 文档对所有 agent 读取面不可见；支持按受众、版本、生效日期等治理规则控制可见性，并提供检索层（Postgres + embedding）。需 Node 24+，可选 Postgres 与 embedding API key。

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

- 知识以 Markdown 编写，发布时按审批状态控制可见性（draft 不到达 agent 读取面）
- 通过 pnpm provision/refresh/serve 提供 agent 直接查询的 MCP/RAG 服务
- 支持 npm/pnpm/bun 三种包管理器初始化完整项目（网站、CI、AGENTS.md）
- 带五篇渐进教程：入门、治理实践、检索服务与拒答演示

## 适用场景

- 把企业政策、规则、标准沉淀为 agent 可引用的单一权威知识源
- 让 AI 助教/辅导 agent 从统一课程与评分标准出题作答
- 知识条目需审批、版本与受众控制的团队知识发布流程

## 场景标签

`RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L145: **Later, when you want AI agents to query your knowledge directly**, you add
> L147: `pnpm provision` once, `pnpm refresh` to publish, and `pnpm serve`. The full
> L71: ## Start here

## 星数曲线

```mermaid
xychart-beta
    title "panaversity/ksor 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 225 --> 239
    line [235, 236, 226, 235, 236, 237, 238, 237, 236, 236]
```

2026-11-18 235 → 2026-12-25 236（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6b108bcf1e1e` · [字段定义](../../DATASET.md)*
