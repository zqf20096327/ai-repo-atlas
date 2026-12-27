# emplio-app/emplio

⭐ 23 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/emplio-app/emplio) · [官网](https://emplio.app) · 组织维护

**面向事务所与代理机构的团队共享自学习 AI 员工**

Emplio 是面向客户服务型业务（代理公司、会计/律所、咨询、工作室）的团队共享 AI 员工：全队通过网页、WhatsApp、Telegram 或桌面应用与它对话，它在自己的容器电脑与浏览器上执行工作，把学到的业务知识写入可读的 git 仓库。关键机制：模型仅获一个 bash 工具（emplio 子命令扩展）；主聊天作为管理者交接并验收任务；每个成员有独立容器与浏览器；记忆即 git；角色、技能与工具由系统自写。需 Docker 与 OpenRouter key，内存规划 4GB 起加每人 2GB。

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

- 单 bash 工具 + emplio 子命令的扩展设计
- 管理者交接与验收：任务线程三层级深，按 Done 标准回退返工
- 记忆以 git 仓库存储，获得 diff/历史/回滚与仓库权限控制
- 自建 agent 角色与技能，可由浏览器录屏生成技能

## 适用场景

- 让 AI 员工为整个团队分配并跟进客户相关工作
- 通过 WhatsApp/Telegram 随时向业务助手下达任务
- 把重复业务流程沉淀为可复用的 agent 角色与技能

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  The AI employee for agencies and firms, shared by the whole team.
> L14: Emplio is one agent for a whole client-servicing business: an agency, an accounting or law firm, a consultancy, a s

## 星数曲线

```mermaid
xychart-beta
    title "emplio-app/emplio 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-27"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-28 22 → 2026-12-27 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9eaa5ed8d06c` · [字段定义](../../DATASET.md)*
