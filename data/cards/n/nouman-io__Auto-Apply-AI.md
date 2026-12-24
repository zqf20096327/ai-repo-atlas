# nouman-io/Auto-Apply-AI

⭐ 20 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/nouman-io/Auto-Apply-AI) · 个人维护

**面向求职者的多 agent 求职工作区：发现、匹配、生成申请并追踪**

由 Next.js 前端与 FastAPI 后端组成的求职自动化工作区，覆盖账户与简历上传、职位发现、匹配打分、申请草稿准备、提交审批与结果追踪。README 明确声明这是早期实现加蓝图提案：注册登录、文件解析校验、Gmail OAuth/SMTP 发送等有部分实现，而 Redis 队列、账单、部分连接器验证等仍属计划。项目强调审批绑定草稿哈希、提交状态机（含 submission_unknown 不可自动重发）等安全机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PDF/DOCX/TXT 文本校验与 ATS 复核，解析结果需候选人确认
- 职位匹配区分硬性资格（eligible/ineligible/unknown）与软相关性并给出理由
- 提交前按申请逐一审批，审批绑定草稿哈希与策略版本
- Gmail OAuth2 最小权限发送，区分 provider_accepted/bounced/submission_unknown 状态

## 适用场景

- 集中管理简历版本、职位发现与投递历史
- 按分数下限批量生成匹配职位的申请草稿
- 通过审批规则让系统代理提交 Gmail 投递并追踪结果

## 场景标签

`多智能体` `浏览器自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L30: Start with individual software and technology job seekers, including remote candidates and candidates who need visa
> L32: The core promise is: **find suitable opportunities, explain the match, prepare an accurate application, and show wh
> L22: > **🚧 Building in the open** — This repository contains an early implementation and a proposed system blueprint. Ca

## 星数曲线

```mermaid
xychart-beta
    title "nouman-io/Auto-Apply-AI 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-24"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `95b133ce9596` · [字段定义](../../DATASET.md)*
