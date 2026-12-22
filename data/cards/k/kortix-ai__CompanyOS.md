# kortix-ai/CompanyOS

⭐ 20,945 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/kortix-ai/CompanyOS) · [官网](https://kortix.com) · 组织维护

**开源的 AI 原生公司操作系统：编排智能体与公司记忆**

以 git 仓库为核心的智能体编排平台：用户在 pi 智能体框架上编写自定义智能体，平台将其部署到各自独立的云端计算机，由调度、签名 webhook、连接器事件等触发器启动，My Kortix 作为统一入口路由任务，多智能体 swarm 可并行运行并支持长上下文延续。技能、记忆、连接器均以文件形式存于用户自有的仓库，支持 Kortix Cloud、VPC 或本地自托管，模型通过自带密钥接入并经 LLM 网关管理。提供 CLI、REST API 与 TypeScript SDK。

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

- 智能体、技能、记忆与连接器以文件形式存于单一 git 仓库
- 每个会话运行在独立云端计算机，空闲休眠、事件唤醒
- 3,000+ 应用连接器，另支持 MCP、OpenAPI、GraphQL、HTTP
- 提供 kortix CLI、REST API、@kortix/sdk 与自托管 Docker Compose 栈

## 适用场景

- 让团队共享同一批智能体、技能与公司记忆协作办公
- 用调度与 webhook 让智能体 24/7 处理周期性任务
- 在自有 VPC 或本地网络自托管整套智能体平台
- 用变更请求流程审核智能体对代码与配置的改动

## 场景标签

`多智能体` `Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L35: Kortix CompanyOS takes the session out of the person's hands. It is a **cloud-native agent harness**: you
> L69: |**Agents**|Custom pi agents: a prompt, a model, permissions, and the skills, tools, commands and pi extensions the
> L76: |**Models**|Kortix-managed models, your own provider keys, a ChatGPT subscription or a Claude subscription. Every r

## 星数曲线

```mermaid
xychart-beta
    title "kortix-ai/CompanyOS 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 20769 --> 20961
    line [20785, 20789, 20798, 20807, 20812, 20818, 20826, 20835, 20846, 20851, 20859, 20863, 20865, 20869, 20885, 20893, 20901, 20905, 20908, 20921, 20927, 20930, 20931, 20932, 20939, 20945]
```

2026-11-23 20,785 → 2026-12-22 20,945（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0254ced27064` · [字段定义](../../DATASET.md)*
