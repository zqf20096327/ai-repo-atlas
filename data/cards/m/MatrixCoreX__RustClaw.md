# MatrixCoreX/RustClaw

⭐ 28 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/MatrixCoreX/RustClaw) · [官网](https://rustclaw.matrixai.one/) · 个人维护 · 中文 README

**树莓派/Ubuntu/macOS 可自托管的 Rust AI agent 平台**

MatrixCoreX 用 Rust 编写的自托管 AI agent 平台，面向 Raspberry Pi、Ubuntu x86_64 与 macOS（Apple silicon/Intel）。用户通过浏览器控制台或绑定的消息渠道（Telegram、微信、飞书、WhatsApp 等）发起提问、处理文件并跟踪任务。核心机制包括：MCP 接入外部工具服务器、将自有文档导入 RAG 知识库并可引用来源、clawd 运行时的任务持久化与检查点恢复、执行/答案验证/交付三类状态分离，以及 Bubblewrap/Seatbelt 进程隔离。源码采用非商业许可，商用需书面许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 连接本地 stdio 或远程 Streamable HTTP 工具服务器
- RAG 知识库导入手册/FAQ/runbook，回答可引用来源
- 多渠道入口：Telegram、微信、飞书、WhatsApp、浏览器 UI
- 执行、答案验证与交付三态分离，支持检查点续跑与进程隔离

## 适用场景

- 在树莓派上自托管一个可接入自有文档的 AI 助手
- 让 agent 跨消息渠道处理文件任务并跟踪执行状态
- 将支持手册导入知识库，问答时引用出处
- 通过 MCP 把内部工具接入 agent 可调用范围

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: MatrixCoreX develops this self-hosted AI agent platform in Rust for Raspberry Pi, Ubuntu, and macOS. The project nam
> L15: Connect external tools through the Model Context Protocol (MCP) and import your own documents into a retrieval-augm
> L101: Agent Runtime's main natural-language path uses a Codex / Claude style agent loop. Before the first planner call, 

## 星数曲线

```mermaid
xychart-beta
    title "MatrixCoreX/RustClaw 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-09", "2026-12-25"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-26 26 → 2026-12-25 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cd7d46c73823` · [字段定义](../../DATASET.md)*
