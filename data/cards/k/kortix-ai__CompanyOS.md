# kortix-ai/CompanyOS

⭐ 20,964 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/kortix-ai/CompanyOS) · [官网](https://kortix.com) · 组织维护

**团队级 AI agent 运行操作系统：编排 agent、连接器与公司记忆**

开源自托管的 agent 平台：用户以 kortix.yaml 在一个 Git 仓库中声明自定义 pi agent、技能、记忆与连接器，由调度、webhook 与连接器事件触发，在各自隔离的云计算机上并行运行，状态持久化。My Kortix 作为统一入口分发任务，swarm 支持数千 agent 并行；上下文填满后在新上下文继续并检索完整会话记录。变更经人工审批的 change request 落地。支持 BYOK 任意模型、LLM 网关预算管控、Docker Compose 自托管于 VPC 或本地网络，宣称 SOC 2 Type II。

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

- agents、skills、memory、connectors 全部以文件形式存于一个自有 Git 仓库（company as code）
- 3,000+ 应用连接器，外加 MCP、OpenAPI、GraphQL 与原始 HTTP
- 每会话独立云计算机，空闲休眠、事件唤醒并保留完整历史
- kortix CLI、REST API 与 TypeScript SDK（@kortix/sdk、@kortix/ui）

## 适用场景

- 让团队共用同一批 agent、技能与公司记忆协作
- 用调度与 webhook 让 agent 全天候自动执行长时任务
- 在自己的 VPC 或本地服务器上自托管整套 agent 平台

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L37: Kortix CompanyOS takes the session out of the person's hands. It is a **cloud-native agent harness**: you
> L78: |**Models**|Kortix-managed models, your own provider keys, a ChatGPT subscription or a Claude subscription. Every r
> L163: Kortix CompanyOS is self-hosting native: one Docker Compose stack in your cloud account, your VPC or on your

## 星数曲线

```mermaid
xychart-beta
    title "kortix-ai/CompanyOS 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 20782 --> 20980
    line [20798, 20807, 20812, 20818, 20826, 20835, 20846, 20851, 20859, 20863, 20865, 20869, 20885, 20893, 20901, 20905, 20908, 20921, 20927, 20930, 20931, 20932, 20939, 20945, 20947, 20954, 20964]
```

2026-11-26 20,798 → 2026-12-25 20,964（+166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `47ea1fb4e254` · [字段定义](../../DATASET.md)*
