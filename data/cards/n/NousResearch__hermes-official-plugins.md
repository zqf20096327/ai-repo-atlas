# NousResearch/hermes-official-plugins

⭐ 1,037 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/NousResearch/hermes-official-plugins) · [官网](https://hermes-agent.nousresearch.com/docs/plugins) · 组织维护

**为 Hermes Agent 提供官方插件合集与插件目录**

Nous Research 维护的 Hermes Agent 官方插件仓库，一个目录收录全部一方插件，通过 hermes plugins 命令从插件目录检索、安装与更新，每个条目固定到已审核的 commit。插件分 official（本仓库）与 community（各作者仓库）两级，覆盖模型提供方（Gemini、Claude 订阅）、消息平台网关（Home Assistant、微信、QQ、X）、MCP 服务器接入（Blender、Snyk、REA）、终端沙箱后端与桌面扩展等。Hermes Agent 本体需另行用安装脚本安装。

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

- hermes plugins search/info/install/update 一行命令管理插件
- 目录条目固定到已审核 commit，更新需通过审核
- 插件覆盖模型提供方、消息网关、MCP 接入与终端沙箱后端
- agent-importers 支持从 OpenClaw、Claude Code、Cursor 等迁移配置

## 适用场景

- 让 Hermes Agent 控制智能家居设备并接收通知
- 用 Claude Pro/Max 订阅驱动 Hermes 而无需单独 API key
- 将现有 Cursor/Claude Code 配置迁移到 Hermes
- 在 HPC 集群上用 Apptainer 容器沙箱运行 agent 终端命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The official plugins for Hermes Agent, built and maintained by Nous Research.
> L24: The Hermes core keeps the parts every user needs: the agent loop, memory, skills, the gateway, model routing and th
> L34: The **Hermes plugin catalog** is the reviewed index of everything you can install: model providers, memory provider

## 星数曲线

```mermaid
xychart-beta
    title "NousResearch/hermes-official-plugins 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 843 --> 1049
    line [860, 869, 875, 889, 908, 918, 921, 928, 931, 940, 943, 959, 966, 973, 975, 979, 986, 993, 998, 1001, 1006, 1011, 1024, 1028, 1032, 1032]
```

2026-12-04 860 → 2027-01-02 1,032（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30e6002809ef` · [字段定义](../../DATASET.md)*
