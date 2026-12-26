# Dusk-Theory/duskcode

⭐ 13 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Dusk-Theory/duskcode) · [官网](https://dusk-theory.github.io/duskcode/) · 组织维护

**Rust 开源编码 agent：桌面/终端/浏览器三客户端，接任意模型**

用 Rust 编写的开源编码 agent，一个核心通过 dusk_protocol 驱动三个客户端：原生桌面应用（duskcode-gui）、全屏终端客户端（支持 SSH 远程运行）与浏览器客户端（--web 启动）。模型连接支持 Anthropic、Google、任意 OpenAI 兼容服务器与本地运行时（Ollama、LM Studio、vLLM），ChatGPT 通过 Workshop 签名插件接入。功能覆盖四种工作模式（MAIN/ORCHESTRATOR/PLAN/TEAM）、按角色的子 agent、审批与沙箱、MCP 服务器、Markdown 技能、项目记忆、Git 分支/提交/PR 操作。聊天存于本地 SQLite，无需账号。仅提供 macOS arm64 与 Linux 构建，无 Windows 版本，处于 1.0 之前阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个核心驱动桌面、终端、浏览器三个客户端，共享同一套会话
- 模型接入：Anthropic/Google API key、OpenAI 兼容服务器、本地 Ollama/LM Studio/vLLM、ChatGPT 插件登录
- TEAM 模式下 agent 以产品负责人方式规划并调度多个按角色的子 agent
- 插件来自签名商店 Workshop，每个插件在沙箱中运行

## 适用场景

- 在终端或 SSH 服务器上让 AI agent 完成项目代码修改与提交
- 让 agent 带领多个子 agent 分角色协作完成开发任务
- 配合本地模型在离线环境下使用编码助手
- 通过 Changes 页面审查 agent 产生的 diff 并推送 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  An open-source coding agent in Rust.
> L4:  The same chats in a native desktop app, a terminal and a browser, with the model provider you choose.
> L83: |Custom|The address of any server that speaks the OpenAI Chat Completions API, and its key if it has one. OpenAI's 

## 星数曲线

```mermaid
xychart-beta
    title "Dusk-Theory/duskcode 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-12-20 10 → 2026-12-26 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `55147f3b372f` · [字段定义](../../DATASET.md)*
