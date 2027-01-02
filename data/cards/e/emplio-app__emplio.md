# emplio-app/emplio

⭐ 24 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/emplio-app/emplio) · [官网](https://emplio.app) · 组织维护

**给代理/事务所等团队用的自学习 AI 员工，可自托管**

Emplio 是面向客户服务型业务（代理公司、会计/律师事务所、咨询工作室）的共享 AI 员工：全团队通过网页、WhatsApp、Telegram 或桌面应用与之交互，它替团队在容器或本机中执行任务、管理客户记录与流程。关键机制包括：模型只获得一个 bash 工具、长任务作为独立 job 在服务器运行、记忆以 git 仓库（Gitea）存储并提供 diff/回滚与权限控制、自写技能（SKILL.md）、应用操作需审批。依赖 Docker 与 OpenRouter key 部署，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 bash 工具架构：所有能力经 emplio 子命令实现
- 记忆即 git：按公司/受限/个人三类仓库存储，支持 diff 与权限
- 自写技能：可录制浏览器操作自动转为 SKILL.md 技能
- 模型分级：保存任务首轮用 Claude Sonnet，后续用 Claude Haiku

## 适用场景

- 让 AI 员工替团队处理客户项目并跟进到完成
- 通过 WhatsApp/Telegram 随时给业务下达任务
- 将重复业务流程固化为可复用的任务与技能

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: Emplio is one agent for a whole client-servicing business: an agency, an accounting or law firm, a consultancy, a s
> L106: - **Models:** anything on OpenRouter. Set `EMPLIO_MODEL_SET` in the server's `.env` to `save`, `default` or `best`

## 星数曲线

```mermaid
xychart-beta
    title "emplio-app/emplio 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-12-04 22 → 2027-01-02 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `30cea63a4f28` · [字段定义](../../DATASET.md)*
