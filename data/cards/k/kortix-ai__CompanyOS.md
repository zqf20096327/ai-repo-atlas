# kortix-ai/CompanyOS

⭐ 20,973 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/kortix-ai/CompanyOS) · [官网](https://kortix.com) · 组织维护

**团队级 AI 公司操作系统：编排 agent、连接数据源、公司即代码**

Kortix CompanyOS 是一个开源的 agent 编排与运行平台：用户在 pi harness 上编写自定义 agent，由调度、webhook、连接器事件等触发，在各自隔离的云计算机上以会话形式运行，支持数千个 agent 并行、后台任务交接与独立 verifier 会话验证。所有 agent、技能、记忆与连接器以文件形式存放在用户拥有的 git 仓库中（company as code），接入 3,000+ 应用及 MCP/OpenAPI/HTTP。模型经 Kortix LLM 网关调用，支持自备 key；提供 Kortix Cloud 托管或 Docker Compose 自托管，含 SAML SSO、审计日志等团队控制功能。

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

- 基于 pi harness 编写自定义 agent，由调度/webhook/连接器事件触发运行
- 每个会话运行在独立隔离云计算机上，空闲休眠、带完整历史唤醒
- agent、技能、记忆与连接器全部以文件形式存于用户拥有的 git 仓库
- 内置 Kortix LLM 网关，支持自有 provider key、ChatGPT/Claude 订阅

## 适用场景

- 让团队通过 My Kortix 统一入口把任务分派给专职 agent 后台执行
- 将公司流程、技能与记忆版本化管理在自有 git 仓库中
- 在自有 VPC 或本地网络自托管整套 agent 平台
- 连接企业既有工具（Slack/Teams/email）驱动 agent 24/7 处理任务

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L39: Kortix CompanyOS takes the session out of the person's hands. It is a **cloud-native agent harness**: you
> L73: |**Agents**|Custom pi agents: a prompt, a model, permissions, and the skills, tools, commands and pi extensions the
> L80: |**Models**|Kortix-managed models, your own provider keys, a ChatGPT subscription or a Claude subscription. Every r

## 星数曲线

```mermaid
xychart-beta
    title "kortix-ai/CompanyOS 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20791 --> 20989
    line [20807, 20812, 20818, 20826, 20835, 20846, 20851, 20859, 20863, 20865, 20869, 20885, 20893, 20901, 20905, 20908, 20921, 20927, 20930, 20931, 20932, 20939, 20945, 20947, 20954, 20964, 20973]
```

2026-11-27 20,807 → 2026-12-26 20,973（+166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `39c2d7029594` · [字段定义](../../DATASET.md)*
