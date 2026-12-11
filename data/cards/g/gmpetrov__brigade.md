# gmpetrov/brigade

⭐ 68 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/gmpetrov/brigade) · [官网](https://www.brigade.lol) · 个人维护

**自托管 AI 队友平台：复用你的 Claude/ChatGPT 订阅跑代理团队**

MIT 许可的自托管平台，将多个以用户自己账号登录的 Claude Code / Codex CLI 实例组织为各司其职的 AI 队友：每个队友拥有独立线程、App 权限、浏览器、记忆与技能库，通过触发器/定时例程自动启动任务，写操作可配置为等待人工审批。支持多个同供应商账号额度接力、云端/本地计算机间迁移线程、手机审批面板，并可接入任意 MCP 服务器。本地运行需 Node.js 24、pnpm 与 Docker（或嵌入式 PostgreSQL 预览脚本），另提供每月 $99 的 Brigade Cloud 托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 队友运行官方 Claude Code / Codex CLI，使用用户自己的订阅账号
- 多账号额度接力：同一供应商账号达限后任务中切换
- 触发器/例程自动启动线程，写操作可配置人工审批
- 支持任意 MCP 服务器接入及 Gmail/GitHub/Stripe 等 App

## 适用场景

- 用已订阅的 Claude Max/ChatGPT Pro 运行多个编码与运营代理
- 统一管理散落在多个终端里的 agent 会话并在手机上审批
- 让代理自动响应支付失败、新 issue、客户邮件等事件

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L170: - **The runner** links a computer to the workspace and runs each thread with the real Claude Code or Codex CLI,
> L179: Brigade is open source under the MIT license. The whole product is in this repository: we don't gate features.

## 星数曲线

```mermaid
xychart-beta
    title "gmpetrov/brigade 星数(近 21 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 74
    line [8, 10, 12, 13, 14, 16, 18, 19, 20, 54, 57, 59, 60, 62, 61, 63, 65, 66, 67, 68, 68]
```

2026-11-12 8 → 2026-12-11 68（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2d408403db61` · [字段定义](../../DATASET.md)*
