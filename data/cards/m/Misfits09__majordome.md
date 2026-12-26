# Misfits09/majordome

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Misfits09/majordome) · [官网](https://majordome.mintlify.site) · 组织维护

**团队自托管编码 agent 平台：沙箱执行任务并开 PR**

面向工程团队的自托管编码 agent 平台：从浏览器、团队聊天（Slack 等）或 GitHub 事件下发编码任务，agent 在独立 Docker/Kubernetes 沙箱中执行并提交签名 PR，可响应评审评论与失败的检查继续工作。支持自研 agent 循环搭配任意模型，或运行官方 Claude Code/Codex；多团队多租户隔离，各自持有密钥与预算；提供 SSO、角色、消费限额与审计日志，单 edition 全开源、无付费层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每会话独立沙箱，不持有 Git 凭据，空闲即回收
- 自研循环可用任意模型，亦可运行官方 Claude Code/Codex
- 多团队多租户：各团队独立的 agent、密钥与预算，数据库级组织隔离
- SSO、角色、消费限额、审计日志包含在开源 edition 中

## 适用场景

- 团队从 Slack 或浏览器给 agent 派发编码任务并自动开 PR
- 评审评论或 CI 检查失败后让 agent 自动接手修改
- 在企业自有基础设施上隔离运行多团队的编码 agent

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: Majordome: your engineering butler. Open-source coding agents for your whole team, each in its own sandbox, on your 
> L9: Give a coding task from the **browser**, your **team chat** or a **GitHub event**. An agent does it in its own **san
> L32: - **The agent you prefer**: Majordome's own loop with any model, or the official Claude Code or Codex. Runtimes

## 星数曲线

```mermaid
xychart-beta
    title "Misfits09/majordome 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3ff28ed378bb` · [字段定义](../../DATASET.md)*
