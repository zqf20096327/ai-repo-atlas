# jasl/cybros.ai

⭐ 20 · Ruby · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/jasl/cybros.ai) · [官网](https://cybros.pages.dev/) · 个人维护

**自托管 agent 内核平台：自建与运行 agent 的统一服务**

Cybros 是自托管 agent 平台，核心为 Nexus 内核：统一管理人类与 agent 成员账户、持久化会话与运行记录、跨供应商的模型网关、工具投递、审批、调度、记忆、用量核算与保留策略。默认 agent rho 是常驻个人助手，可通过浏览器、Telegram 或编辑器交互，并经 runner 在用户机器上执行编码任务；rho 仅基于 Nexus 公开 API 构建，兼作自建 agent 的参考实现。面向专业用户与小团队，支持自带模型供应商（API key、订阅授权或本地服务）。滚动发布，接口与数据库 schema 可能不兼容变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Nexus 内核：模型网关、审批、调度、记忆、用量核算与保留策略
- rho 默认 agent 可经浏览器/Telegram/编辑器交互，并作自建 agent 参考实现
- Runners 在文件所在的工作站/服务器/容器执行工具，仅主动连接 Nexus
- 提供 Ruby、TypeScript、Rust 三种 SDK 与 OpenAPI 3.2 参考

## 适用场景

- 在自己的笔记本/局域网服务器/公网主机上自托管 agent 平台
- 配置 API key、订阅授权或本地端点后与常驻助手对话
- 通过 runner 让 agent 在本地项目上执行编码任务
- 基于公开 API 和 SDK 构建自己的 agent

## 场景标签

`模型网关` `AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Cybros is a self-hosted agent platform: a managed agent kernel you run on your
> L7:  conversations and runs, a model gateway across providers, tool delivery to
> L11:  your projects through a runner. It is built only on Nexus's public APIs, so it

## 星数曲线

```mermaid
xychart-beta
    title "jasl/cybros.ai 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `421838067143` · [字段定义](../../DATASET.md)*
