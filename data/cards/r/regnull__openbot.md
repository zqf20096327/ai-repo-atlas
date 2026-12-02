# regnull/openbot

⭐ 48 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/regnull/openbot) · 个人维护

**自托管多智能体机器人团队运行平台，支持工具与长期记忆**

OpenBot 是一个开源、自托管的平台，用于运行一组持久化 AI 机器人：每个机器人有名称、描述与行为指令，在共享线程中与人及其他机器人通信，使用可插拔工具（内置 shell/file/HTTP、自定义 Python 插件、任意 MCP 服务器），并维护可搜索的长期记忆（LangMem）。统一 actor 模型让机器人、人类与外部系统通过持久收件箱互换消息；@mention 实现机器人间交接并带跳数上限。带 React 前端、Electron 桌面应用、敏感操作人工审批机制，README 提示 run_shell 未沙箱化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 actor 模型：机器人/人类/外部系统均为带持久收件箱的 actor
- 多机器人工作流：@mention 交接、默认机器人路由、防循环跳数上限
- 工具支持 MCP 服务器（remote/stdio，含 OAuth）与自定义 Python 插件目录
- 敏感动作人工审批（ask_human、逐工具审批标志）与 LangSmith 追踪

## 适用场景

- 自托管搭建一组可互相协作的 AI 机器人团队
- 让机器人组合成代码提交-评审-测试类的流水线工作流
- 将外部系统通过签名 webhook 或 REST API 接入机器人对话

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: OpenBot is an open-source, self-hosted platform for running a team of persistent AI bots. Each
> L25: Everything in OpenBot — bots, humans, and external systems — is an **actor** with a persistent
> L48: - **Tools**: built-in shell/file/HTTP tools rooted at a workspace directory, a plugin

## 星数曲线

```mermaid
xychart-beta
    title "regnull/openbot 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-25", "2026-11-29", "2026-12-02"]
    y-axis "stars" 32 --> 49
    line [34, 35, 36, 33, 42, 41, 42, 43, 44, 45, 46, 47, 48, 48]
```

2026-10-30 34 → 2026-12-02 48（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `77eafa7eaab5` · [字段定义](../../DATASET.md)*
