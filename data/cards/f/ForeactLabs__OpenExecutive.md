# ForeactLabs/OpenExecutive

⭐ 5,932 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ForeactLabs/OpenExecutive) · [官网](https://openexecutive.ai) · 组织维护

**给管理者提供可授权审批的 AI 虚拟高管团队**

由 ForeAct Labs 开发的开源虚拟高管团队应用：一个统一的高管形象背后是九个专家 agent（战略/财务/人事/法务/运营/营销/产品/销售/董事会），由编排器分发任务，用户只看到一个声音。支持审批分级与金额范围、情景记忆（SQLite）、双层 RAG 知识（内置 + 企业文档入 ChromaDB）、内置定时任务调度器、Chrome 扩展浏览器操作，以及 Slack/Discord/Telegram/邮件/Notion 等集成。后端 FastAPI + uv，前端 Next.js 16，Apache 2.0，另有云端托管版。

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

- 一个统一高管声音 + 九个专家 agent + 分诊 agent 的多 agent 架构
- Approvals 审批机制：Careful/Balanced/Hands-off 与按金额/人员自定义规则
- 双层 RAG（内置 MBA 知识 + 企业文档）与跨会话情景记忆
- Chrome 扩展让 agent 操作浏览器完成任务，不输入密码/卡号

## 适用场景

- 让虚拟高管按审批范围代发邮件、订会议、答复客户
- 把企业文档接入知识库做组织级问答与跟进提醒
- 作为busy领导者的数字分身起草其口吻的邮件回复

## 场景标签

`多智能体` `RAG` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: Open Executive is designed to transform leadership and management. Highly configurable, it can be deployed at any ma
> L22: Developed by ForeAct Labs, Open Executive provides a single coherent executive voice backed by nine specialist AI a
> L58: **Knowledge** — Two retrieval layers per specialist call: (1) built-in MBA-level Markdown (`packages/core/openexecu

## 星数曲线

```mermaid
xychart-beta
    title "ForeactLabs/OpenExecutive 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5846 --> 5939
    line [5853, 5856, 5860, 5862, 5866, 5873, 5875, 5881, 5884, 5891, 5893, 5895, 5896, 5903, 5904, 5908, 5911, 5912, 5913, 5921, 5922, 5923, 5927, 5931, 5932]
```

2026-12-02 5,853 → 2026-12-31 5,932（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1b2a2afd02a7` · [字段定义](../../DATASET.md)*
