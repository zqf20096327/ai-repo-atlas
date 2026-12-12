# ForeactLabs/OpenExecutive

⭐ 5,891 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ForeactLabs/OpenExecutive) · [官网](https://openexecutive.ai) · 组织维护

**企业高管的虚拟高管团队：8 专家 Agent 代拟邮件与执行事务**

由 ForeAct Labs 开发的开源虚拟高管系统：一个统一高管人设背后由 9 个职能专家 Agent（战略、财务、人力、法务、运营、营销、产品、销售、董事会沟通）与一个分诊 Agent 支持。内置 MBA 级知识库与公司文档双层 RAG（ChromaDB）、跨会话情景记忆（SQLite）、调度器、审批分级与支出额度治理。可代拟 Gmail/Outlook 邮件、通过 Chrome 扩展操作网页，集成 Slack、Discord、Telegram、Notion、Confluence 等。后端 FastAPI + Next.js，托管云版在 openexecutive.ai 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个职能专家 Agent 与统一高管人设输出，内部架构不暴露
- 双层 RAG：内置知识库 + 公司文档 ChromaDB 集合
- 情景记忆：后台 Claude Haiku 通道抽取决策存入 SQLite
- Careful/Balanced/Hands-off 三级审批与按金额/人员/公司自定义规则

## 适用场景

- 让 AI 以统一高管口吻回答业务咨询并跟进后续事项
- 按审批额度代发邮件、订会议、回复客户
- 同步公司知识库（Drive/OneDrive/Notion/Confluence）供问答引用

## 场景标签

`多智能体` `RAG` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22: Developed by ForeAct Labs, Open Executive provides a single coherent executive voice backed by nine specialist AI a
> L58: **Knowledge** — Two retrieval layers per specialist call: (1) built-in MBA-level Markdown (`packages/core/openexecu
> L72: **Bring your own model.** Open Executive runs on Claude, on any model OpenRouter offers (GPT, Gemini, Llama, DeepSe

## 星数曲线

```mermaid
xychart-beta
    title "ForeactLabs/OpenExecutive 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5799 --> 5891
    line [5806, 5812, 5814, 5819, 5824, 5829, 5834, 5837, 5836, 5833, 5834, 5841, 5844, 5847, 5849, 5853, 5856, 5860, 5862, 5866, 5873, 5875, 5881, 5884]
```

2026-11-13 5,806 → 2026-12-12 5,884（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7e4ae2fa7c1e` · [字段定义](../../DATASET.md)*
