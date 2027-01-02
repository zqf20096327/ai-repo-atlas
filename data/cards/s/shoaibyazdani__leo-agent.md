# shoaibyazdani/leo-agent

⭐ 7 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/shoaibyazdani/leo-agent) · 个人维护

**模块化自主智能体平台：持久任务、分层记忆、多智能体协作**

LEO 是一个模块化、与供应商无关的个人自主智能体平台，提供持久任务、分层记忆、专家智能体委派、原生工具/技能、带审计的审批门，以及本地 CLI/API/dashboard 三种交互面。安装脚本通过 uv 配置 Python 3.12 私有 virtualenv，向导式配置模型供应商、密钥与消息通道（WhatsApp 等），服务默认绑定 127.0.0.1，密钥仅写入本地私有文件。模型端点与凭据不硬编码，支持 OpenCode 推理网关等预设，高风险 shell 操作走审批策略，所有许可决定记录在 SQLite 审计库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体委派与分层记忆（SOUL/USER/MEMORY.md 模板 + SQLite 持久记忆）
- 供应商无关的模型路由：主/备/视觉三槽位、可轮换密钥环境变量
- 审批门与审计：高风险操作需显式批准，决策记录于 SQLite
- 智能 shell 策略（smart/manual/off）+ 硬性拒绝命令列表

## 适用场景

- 搭建本地优先、带审批审计的个人智能体平台
- 通过 WhatsApp 个人号接入智能体对话
- 用 CLI/dashboard 管理多模型供应商与任务调度

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: # LEO — Autonomous Agent OS
> L3: A modular, provider-independent personal AI platform: durable tasks, layered
> L207: The default server binds to `127.0.0.1`. High-risk actions require explicit

## 星数曲线

```mermaid
xychart-beta
    title "shoaibyazdani/leo-agent 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-10 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0093858e221a` · [字段定义](../../DATASET.md)*
