# kortix-ai/CompanyOS

⭐ 20,978 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/kortix-ai/CompanyOS) · [官网](https://kortix.com) · 组织维护

**给企业团队托管运行 AI agent 的开源操作系统**

定位为 AI 原生公司的开源操作系统：把 agent、技能、记忆与连接器集中在一个自有的 Git 仓库中（company as code），用 kortix.yaml 声明。基于开源 agent harness pi 编写自定义 agent，由调度、签名 webhook、连接器事件触发；每个会话运行在独立云计算机上，空闲休眠、事件唤醒，支持数千 agent 并行的 swarm 与后台交接，独立 verifier 会话确认结果后经人审批合并。提供 web/桌面/移动端、Slack/Teams/email 与 MCP 入口，模型经 Kortix LLM 网关按预算与权限路由，支持 BYOK 任意模型与云托管或 VPC/on-prem 自托管（Docker Compose），含 SAML SSO、审计日志等安全控制。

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

- agent、技能、记忆、连接器以文件形式存在一个自有 Git 仓库（company as code）
- 每会话独立云计算机：空闲休眠、事件唤醒并保留完整历史
- 3,000+ 应用连接器，另支持 MCP、OpenAPI、GraphQL 与原始 HTTP
- kortix CLI、REST API、TypeScript SDK 与云/VPC/on-prem 自托管部署

## 适用场景

- 让团队共享同一批 agent、技能与公司记忆协同工作
- 用调度与 webhook 让 agent 7×24 自动执行长周期任务
- 在自己的 VPC 或本地网络自托管整套 agent 平台
- 通过变更请求机制人工审批 agent 产生的改动

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The open-source CompanyOS: the operating system for the AI-native company.**
> L39: Kortix CompanyOS takes the session out of the person's hands. It is a **cloud-native agent harness**: you
> L80: |**Models**|Kortix-managed models, your own provider keys, a ChatGPT subscription or a Claude subscription. Every r

## 星数曲线

```mermaid
xychart-beta
    title "kortix-ai/CompanyOS 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 20811 --> 20993
    line [20826, 20835, 20846, 20851, 20859, 20863, 20865, 20869, 20885, 20893, 20901, 20905, 20908, 20921, 20927, 20930, 20931, 20932, 20939, 20945, 20947, 20954, 20964, 20973, 20976, 20978, 20978]
```

2026-11-30 20,826 → 2026-12-29 20,978（+152）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `403677237685` · [字段定义](../../DATASET.md)*
