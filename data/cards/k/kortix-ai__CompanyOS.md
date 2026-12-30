# kortix-ai/CompanyOS

⭐ 20,986 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/kortix-ai/CompanyOS) · [官网](https://kortix.com) · 组织维护

**开源 AI 公司操作系统：连接数据源并编排团队 Agent**

Kortix CompanyOS 定位为 AI 原生公司的开源操作系统：将 Agent、技能、公司记忆与连接器集中在一个自有的 Git 仓库中，以 company-as-code 方式管理。Agent 基于 pi 编写，由定时任务、webhook 与连接器事件触发，每个会话运行在独立的云计算机上，支持多 Agent 并行（swarms）、后台任务交接与独立验证会话确认结果。提供 Web/桌面/移动端、Slack/Teams、CLI、REST API 与 TypeScript SDK 入口，支持 Kortix Cloud 托管或 Docker Compose 自托管（VPC/本地），模型 BYOK 接入。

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

- Agent、技能、记忆与连接器以文件形式存于单一 Git 仓库（company-as-code）
- 事件驱动触发：定时、签名 webhook、连接器/App 事件启动 Agent
- 每会话独立云计算机，空闲休眠、唤醒恢复完整历史
- 3,000+ 应用连接器，另支持 MCP、OpenAPI、GraphQL 与原始 HTTP

## 适用场景

- 团队共享一套 Agent、技能与公司记忆协作办公
- 用定时任务和 webhook 让 Agent 24/7 自动处理业务流程
- 在自己的 VPC 或本地网络中自托管整套 Agent 平台

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: Connect your data and orchestrate agents across your team. Share agent skills, company memory and
> L37: Kortix CompanyOS takes the session out of the person's hands. It is a **cloud-native agent harness**: you
> L78: |**Models**|Kortix-managed models, your own provider keys, a ChatGPT subscription or a Claude subscription. Every r

## 星数曲线

```mermaid
xychart-beta
    title "kortix-ai/CompanyOS 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 20810 --> 21002
    line [20826, 20835, 20846, 20851, 20859, 20863, 20865, 20869, 20885, 20893, 20901, 20905, 20908, 20921, 20927, 20930, 20931, 20932, 20939, 20945, 20947, 20954, 20964, 20973, 20976, 20978, 20986]
```

2026-12-01 20,826 → 2026-12-30 20,986（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `20a45911b8ad` · [字段定义](../../DATASET.md)*
