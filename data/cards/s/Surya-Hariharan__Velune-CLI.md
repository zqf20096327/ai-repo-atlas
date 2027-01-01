# Surya-Hariharan/Velune-CLI

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Surya-Hariharan/Velune-CLI) · [官网](https://velune-cli.vercel.app/) · 个人维护

**本地优先的终端 AI 编码代理，改动前征求用户批准**

运行在终端的编码代理，提供代码库理解、持久化项目记忆、自主任务执行与 MCP 集成。核心机制为计划-批准工作流：/plan 规划、逐条编辑批准、/diff 查看、/rewind 回退；声明隐私上不向 Velune 发送数据。内置 Rust 推理引擎，可在消费级硬件上运行本地 GGUF 模型，也可连接云厂商。一条命令安装于 Windows/macOS/Linux，无需 Python。当前为 beta，命令默认在本机运行，不处于沙箱，除非开启 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- /plan → 逐条批准 → /diff → /rewind 的编辑审批工作流
- 内置 Rust 推理引擎，可在消费级硬件运行本地 GGUF 模型
- 支持 MCP 服务器、Docker 及多数据库集成
- 本地（Ollama/LM Studio/Hugging Face）与 14 家云厂商模型接入

## 适用场景

- 在终端里让 AI 代理执行编码任务并逐条审批改动
- 在本地消费级硬件上运行模型做代码辅助
- 通过 MCP 服务器和数据库连接扩展代理能力

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L1: Velune: a coding agent for your terminal that asks before it changes your code
> L5:  Your models. Your machine. Your approval. Free, open source, local or cloud. Plan with /plan, approve each edit, ch
> L7:  1: install with one command on Windows, macOS or Linux, no Python needed. 2: run velune setup and choose a model. 3

## 星数曲线

```mermaid
xychart-beta
    title "Surya-Hariharan/Velune-CLI 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `99a6def56317` · [字段定义](../../DATASET.md)*
