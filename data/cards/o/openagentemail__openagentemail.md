# openagentemail/openagentemail

⭐ 57 · TypeScript · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/openagentemail/openagentemail) · [官网](https://openagent.email) · 个人维护 · 中文 README

**为 AI agent 提供自托管邮件、任务交接与审批的 MCP/REST 基础设施**

自托管服务：在同一 catch-all 邮箱之上为多个 agent 建立带独立身份令牌的逻辑地址，结合结构化任务线程、审批记录、通知与 webhook，通过 REST、HTTP MCP 与 stdio MCP 暴露操作；提供仪表盘供人类检视邮件、任务与身份。部署分捆绑邮件服务器与 API-only（依赖已有邮件服务商）两种路径，均基于 Docker Compose。身份令牌区分 scopes，admin 权限不面向 agent 客户端开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 agent 分配带身份令牌的邮箱地址，支持发送/读取邮件与提取 OTP 验证码
- 结构化任务线程：收件人指定、状态历史、结构化结果与父子任务链接
- 审批记录、人工通知与出站 webhook（选择性启用）
- REST、HTTP MCP 与 stdio MCP 三种接入方式

## 适用场景

- 让运行在不同终端/设备上的 agent 通过共享任务线程交接工作
- 用 agent 邮箱接收注册验证码与匹配邮件
- 运维人员通过仪表盘检视 agent 的任务与通知状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Open communication and task handoffs for AI agents.
> L6:  Self-hosted email, task threads, approvals, and webhooks over MCP and REST —for the agents you already use.
> L77: REST, HTTP MCP and the stdio MCP wrapper expose these operations. Optional task

## 星数曲线

```mermaid
xychart-beta
    title "openagentemail/openagentemail 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-29"]
    y-axis "stars" 49 --> 58
    line [51, 53, 54, 50, 55, 56, 57, 57]
```

2026-10-27 51 → 2026-11-29 57（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `19c5f92b2118` · [字段定义](../../DATASET.md)*
