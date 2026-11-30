# NousResearch/hermes-official-plugins

⭐ 836 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/NousResearch/hermes-official-plugins) · [官网](https://hermes-agent.nousresearch.com/docs/plugins) · 组织维护

**Hermes Agent 官方插件集：一条命令安装官方集成**

Nous Research 维护的 Hermes Agent 第一方插件仓库，经 Hermes 插件目录（按评审过的 commit 固定版本）分发。插件覆盖：Home Assistant 与 Spotify 等产品集成、个人微信/QQ/X 加密私信等消息网关、Claude 订阅作为模型提供方、Memory Wiki 仪表盘、Langfuse 观测、Blender/Snyk/Meshy 等 MCP 服务器封装、Bubblewrap 与 Apptainer 沙箱终端后端，以及从 Claude Code/Cursor 等 agent 迁移配置的导入器。各插件通过 hermes plugins install 安装，部分需对应平台账号或外部工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全部第一方插件经 Hermes 插件目录评审并固定到 commit 安装
- 覆盖消息网关（微信/QQ/X 加密私信）、Home Assistant、Spotify 等集成
- Claude Pro/Max 订阅可直接作为模型提供方（经 Claude Code CLI）
- 内置 OpenClaw/Claude Code/Codex/Cursor 等 agent 配置一键导入

## 适用场景

- 让 Hermes Agent 控制智能家居设备并接收通知
- 在微信/QQ/X 私信中与自己的 agent 对话
- 用订阅而非按 token 计费的方式运行 Hermes
- 把已有 Claude Code/Cursor 的配置迁移到 Hermes

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  The official plugins for Hermes Agent, built and maintained by Nous Research.
> L24: The Hermes core keeps the parts every user needs: the agent loop, memory, skills, the gateway, model routing and th
> L34: The **Hermes plugin catalog** is the reviewed index of everything you can install: model providers, memory provider

## 星数曲线

```mermaid
xychart-beta
    title "NousResearch/hermes-official-plugins 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 424 --> 873
    line [518, 522, 535, 550, 556, 563, 461, 630, 650, 657, 668, 686, 718, 736, 751, 763, 768, 775, 779, 786, 790, 795, 813, 819, 824, 830, 836]
```

2026-10-28 518 → 2026-11-30 836（+318）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `66d061b2870b` · [字段定义](../../DATASET.md)*
