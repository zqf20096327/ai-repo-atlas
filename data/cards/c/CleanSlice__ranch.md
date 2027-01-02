# CleanSlice/ranch

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/CleanSlice/ranch) · [官网](https://ranch.cleanslice.org) · 组织维护

**自托管 Kubernetes 平台：为产品部署并管控 AI agent**

将 AI agent 以 pod 形式运行在用户自己的 Kubernetes 集群上：以模板描述 agent、按需启动多个实例，每个 agent 持有各自的工具、文件、密钥与知识库。提供面向使用者的聊天控制台、面向运维的管理面板（LLM 密钥、MCP 服务器、评估、用量与成本），并支持 A2A 互连、Telegram/HTTP/脚本标签等外部接入。技术栈为 NestJS API + Nuxt 前端，经 Argo Workflows 启动 agent pod，数据存 PostgreSQL，文件存 S3 兼容存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 以 Kubernetes pod 运行，可单独设置 CPU/内存并查看实时状态
- 管理面板集中管理 LLM 密钥、技能、MCP 服务器、评估与成本计量
- A2A 协议连接 peer agent，实现跨 agent 问题委派
- 提供 Chrome 扩展，将浏览器登录会话交给 agent 使用

## 适用场景

- 在自有服务器上为产品嵌入 AI agent 聊天能力
- 统一查看每个 agent 的行为、成本与访问权限
- 通过公开链接分享单个 agent 对话

## 场景标签

`聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Ranch runs AI agents as pods on Kubernetes. You describe an agent once as a template, start as many as you need, and
> L37: - **An admin panel for operators.** LLM keys, skills, MCP servers, knowledge bases, evaluations, usage and cost per
> L160: The API is the only thing people and other systems talk to. It keeps agents, templates and chats in PostgreSQL, as

## 星数曲线

```mermaid
xychart-beta
    title "CleanSlice/ranch 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-21 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5d8177ef9c85` · [字段定义](../../DATASET.md)*
