# MiniMax-AI/OpenAgentCore

⭐ 407 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/MiniMax-AI/OpenAgentCore) · [官网](https://openagentcore.dev/) · 组织维护 · 中文 README

**自托管的开源 Managed Agents 运行时：定义一次、沙箱长会话运行**

以 Go 实现的开源 Managed Agents 基础设施：定义一次 agent，即可在自有机器上、使用自有模型的隔离沙箱中运行长会话，会话中调用工具、读写工作区文件。提供 Web Console 管理界面与 `oac` CLI，覆盖模型接入、agent/环境/会话管理、凭据管理、模板分发、权限控制，并支持与 Feishu/Lark 对接及多机部署模式。Linux 下经 Docker 安装脚本部署，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 定义一次后在独立沙箱中运行长会话并调用工具
- 提供 Console 网页界面与 oac CLI 两种使用方式
- 支持凭据管理、模板分发、多机部署模式
- 可对接 Feishu/Lark 与 agent 对话

## 适用场景

- 自托管运行调用工具完成任务的 agent
- 让其他脚本或 agent 通过 CLI 调用 agent
- 把可复用的 agent 配置打包成模板交给他人

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open-source implementation of Managed Agents. Define an agent once, then run it in long sessions that call tools 
> L21: Open the Console address it prints, create the account, and follow the three steps: connect a model, create an agen

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/OpenAgentCore 星数(近 22 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 349 --> 412
    line [354, 357, 358, 360, 361, 362, 365, 366, 367, 372, 374, 375, 379, 390, 398, 402, 403, 404, 405, 406, 407, 407]
```

2026-11-30 354 → 2026-12-29 407（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fc504bb25ef6` · [字段定义](../../DATASET.md)*
