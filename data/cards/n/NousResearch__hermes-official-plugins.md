# NousResearch/hermes-official-plugins

⭐ 908 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/NousResearch/hermes-official-plugins) · [官网](https://hermes-agent.nousresearch.com/docs/plugins) · 组织维护

**Hermes Agent 的官方插件合集：接入智能家居、消息平台与模型订阅**

Nous Research 维护的 Hermes Agent 官方插件仓库，每个插件一个目录，经 Hermes 插件目录以固定 commit 安装。覆盖多类插件：网关平台（Home Assistant、个人微信、QQ Bot、X 加密私信）、模型 provider（Google Gemini、Claude 订阅）、MCP 服务器（Blender、Snyk、TouchDesigner、REA 逆向）、终端沙箱后端（Bubblewrap、Singularity/Apptainer）、可观测性（Langfuse）、agent 迁移导入器，以及将 Hermes 暴露为 MCP 服务器的 mcp-serve。各插件独立发布，可按需安装。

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

- 包含 Home Assistant、个人微信、QQ Bot、X Chat 等网关平台插件
- Claude 订阅 DirectSDK 插件可经 Claude Code CLI 使用 Claude Pro/Max 订阅驱动 agent 回合
- 提供 OpenClaw/Claude Code/Codex/Cursor 等其他 agent 配置的一键导入
- 提供 Bubblewrap 与 Singularity/Apptainer 两种终端沙箱后端

## 适用场景

- 让 Hermes Agent 通过 REST API 控制 Home Assistant 设备并推送通知
- 用 Claude Pro/Max 订阅而非按 token 计费来运行 Hermes
- 在 HPC 或共享机器上把 agent 终端命令跑在无 root 的容器沙箱里
- 把已有的 Claude Code 或 Cursor 配置迁移到 Hermes

## 场景标签

 · 领域:AI Agent 生态/插件

## 证据(README 行号)

> L5:  The official plugins for Hermes Agent, built and maintained by Nous Research.
> L24: The Hermes core keeps the parts every user needs: the agent loop, memory, skills, the gateway, model routing and th
> L34: The **Hermes plugin catalog** is the reviewed index of everything you can install: model providers, memory provider

## 星数曲线

```mermaid
xychart-beta
    title "NousResearch/hermes-official-plugins 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 644 --> 932
    line [668, 686, 718, 736, 751, 763, 768, 775, 779, 786, 790, 795, 813, 819, 824, 830, 836, 846, 850, 860, 869, 875, 889, 908, 908]
```

2026-11-12 668 → 2026-12-11 908（+240）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `dc3b097d2a6d` · [字段定义](../../DATASET.md)*
