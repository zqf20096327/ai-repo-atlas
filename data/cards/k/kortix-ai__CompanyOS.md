# kortix-ai/CompanyOS

⭐ 20,947 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/kortix-ai/CompanyOS) · [官网](https://kortix.com) · 组织维护

**团队级 AI Agent 编排与自托管运行平台**

定位为企业/团队的 Agent 编排操作系统：将 agent、技能、记忆与连接器收于一个自有的 git 仓库，以 YAML 声明。提供定时/webhook/连接器事件触发、后台会话交接与多 agent 并行 swarm、独立云沙箱会话机、长期记忆检索、变更请求审批、SAML SSO 与审计日志。提供 CLI、REST API 与 TypeScript SDK；支持 Kortix 云托管或 Docker Compose 自托管于 VPC/本地网络。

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

- agent/技能/记忆/连接器以文件形式存于单一自有 git 仓库
- 支持定时、webhook、连接器事件等无人工触发的 event-driven 调度
- 每个会话运行在独立云沙箱机，空闲休眠且状态持久
- 提供 CLI、REST API、TypeScript SDK 及 MCP/OpenAPI/HTTP 连接器

## 适用场景

- 团队共享一套 agent、技能与公司记忆协作办公
- 用定时与 webhook 让 agent 7×24 执行长周期任务
- 在自有 VPC 或本地网络自托管整套 agent 平台
- 通过变更请求与审批规则管控 agent 产出的合入

## 场景标签

`Agent 记忆` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L35: Kortix CompanyOS takes the session out of the person's hands. It is a **cloud-native agent harness**: you
> L76: |**Models**|Kortix-managed models, your own provider keys, a ChatGPT subscription or a Claude subscription. Every r
> L161: Kortix CompanyOS is self-hosting native: one Docker Compose stack in your cloud account, your VPC or on your

## 星数曲线

```mermaid
xychart-beta
    title "kortix-ai/CompanyOS 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 20769 --> 20963
    line [20785, 20789, 20798, 20807, 20812, 20818, 20826, 20835, 20846, 20851, 20859, 20863, 20865, 20869, 20885, 20893, 20901, 20905, 20908, 20921, 20927, 20930, 20931, 20932, 20939, 20945, 20947]
```

2026-11-24 20,785 → 2026-12-23 20,947（+162）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `88785098b41a` · [字段定义](../../DATASET.md)*
