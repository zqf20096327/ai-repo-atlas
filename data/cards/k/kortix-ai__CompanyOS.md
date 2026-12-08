# kortix-ai/CompanyOS

⭐ 20,865 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/kortix-ai/CompanyOS) · [官网](https://kortix.com) · 组织维护

**企业 AI agent 操作系统：编排 agent、连接数据、git 仓库管理**

开源的『AI 原生公司操作系统』：以 git 仓库声明 agent、技能、记忆与连接器（company as code），通过云原生 agent harness pi 构建自定义 agent，由调度、webhook、连接器事件触发，各会话运行在独立云电脑上并可数千并行。核心机制包括 My Kortix 路由 agent、swarm 后台协作、独立 verifier 会话核验结果、LLM 网关统一管理模型密钥与预算。提供云托管与 Docker Compose 自托管两种部署方式，支持 SAML SSO、审计日志等企业控制。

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

- agent/技能/记忆/连接器全部以文件形式存于单一 git 仓库
- 每会话独立云电脑，空闲休眠、事件唤醒且状态持久
- 3,000+ 应用连接器，另支持 MCP、OpenAPI、GraphQL 与 HTTP
- kortix CLI、REST API 与 TypeScript SDK 供二次开发

## 适用场景

- 把公司流程定义为 agent 工作流并 24/7 无人值守运行
- 在自有 VPC/本地网络自托管部署企业 agent 平台
- 让团队通过 Slack/Teams/web 与同一组共享 agent 协作

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The open-source CompanyOS: the operating system for the AI-native company.**
> L35: Kortix CompanyOS takes the session out of the person's hands. It is a **cloud-native agent harness**: you
> L76: |**Models**|Kortix-managed models, your own provider keys, a ChatGPT subscription or a Claude subscription. Every r

## 星数曲线

```mermaid
xychart-beta
    title "kortix-ai/CompanyOS 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 20544 --> 20894
    line [20573, 20635, 20654, 20670, 20692, 20715, 20738, 20751, 20758, 20762, 20773, 20779, 20782, 20785, 20789, 20798, 20807, 20812, 20818, 20826, 20835, 20846, 20851, 20859, 20863, 20865, 20865]
```

2026-11-08 20,573 → 2026-12-08 20,865（+292）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `efed5304c789` · [字段定义](../../DATASET.md)*
