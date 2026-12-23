# fekikarim/AnOps

⭐ 6 · TypeScript · 推送 2026-11-10 · [GitHub](https://github.com/fekikarim/AnOps) · 组织维护

**面向中小企业的多租户 AI 业务管理平台**

AnOps 是一个多租户 SaaS 业务平台，覆盖 HR 与薪酬、财务、库存、采购、制造、营销、博客社区等十个应用模块，各模块共享同一套记录。平台包含 AI Command Center：角色感知助手通过 144 个注册工具读取数据，写操作经确定性服务校验并由人工确认后执行。订阅制计费走 Stripe，AnOps AI 仅限 MaxOps 计划。技术栈为 Next.js 16 + MongoDB，提供 PWA 与离线支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Command Center：144 个注册工具、135 个模块命令，模型提案、确定性服务执行
- 写操作人工确认 + 审计日志，Groq/OpenRouter/Gemini 三级 provider 故障转移
- 十个业务应用模块共享同一记录，多租户角色与服务端租户隔离
- 整数微小单位记账与 append-only 库存台账，副本集事务

## 适用场景

- 中小企业在一个工作台管理 HR、财务、库存与生产
- 通过自然语言指令让 AI 助手代为执行业务操作并逐条确认
- 为组织订阅按应用计费的 SaaS 业务套件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9:  A multi-tenant, AI-native business platform for small and mid-sized companies.
> L96: |**AnOps AI**|✅|The AI Command Center: a role-aware assistant that reads and, after confirmation, changes data in s
> L116: ## 🤖 AnOps AI Command Center

## 星数曲线

```mermaid
xychart-beta
    title "fekikarim/AnOps 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-19", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-03 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `48cdcf60ea12` · [字段定义](../../DATASET.md)*
