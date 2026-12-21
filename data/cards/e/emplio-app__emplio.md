# emplio-app/emplio

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/emplio-app/emplio) · [官网](https://emplio.app) · 组织维护

**团队共享的自学习 AI 员工，供机构分配并跟进工作**

面向代理公司、会计/律所、咨询工作室等客户服务型团队的单一 AI 员工，全员可通过网页、WhatsApp、Telegram 或桌面应用与之对话。它记录客户信息、分发并跟进任务，在自己的容器计算机与浏览器中执行操作，将所学以 Markdown 写入 git 仓库作为记忆。机制上采用单一 bash 工具加 `emplio` 子命令、管理者-执行者三级交接、自建 agent 角色与技能、按人隔离的容器网络。需要 Docker 与 OpenRouter key，默认按 4 GB 内存规划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理者-执行者交接机制，线程可三级嵌套，管理者核对完成标准并返工
- agent 角色、技能、工具由系统在工作中自建，记忆以 git 仓库存储（diff/历史/回滚）
- 每人独立容器、浏览器与 Docker 网络，敏感网络隔离
- 通过 OpenRouter 接入模型，请求设置 data_collection: deny

## 适用场景

- 代理公司让 AI 员工统一接待客户并分派跟进任务
- 团队通过 WhatsApp/Telegram 与共享 AI 协作
- 将重复性业务流程固化为自动化与自建技能

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Emplio is one agent for a whole client-servicing business: an agency, an accounting or law firm, a consultancy, a s
> L108: - **Models:** anything on OpenRouter. Settings has three presets (Standard, Smarter, Best), or you pick a model fo

## 星数曲线

```mermaid
xychart-beta
    title "emplio-app/emplio 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-16", "2026-12-21"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-22 22 → 2026-12-21 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ccee8f4fe80e` · [字段定义](../../DATASET.md)*
