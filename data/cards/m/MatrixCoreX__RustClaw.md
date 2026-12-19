# MatrixCoreX/RustClaw

⭐ 28 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/MatrixCoreX/RustClaw) · [官网](https://rustclaw.matrixai.one/) · 个人维护 · 中文 README

**自托管 Rust AI agent 平台：树莓派/Ubuntu/macOS 运行任务**

用 Rust 编写的自托管 AI agent 平台，面向树莓派、Ubuntu 与 macOS 用户。核心机制：Agent 循环决定回答、澄清或调用能力（capability），通过 MCP 接入本地 stdio 或远程 HTTP 工具服务器，文档导入 RAG 知识库并引用来源；支持 Telegram、微信、飞书、WhatsApp 等多渠道入口与浏览器控制台。任务以 task_id 持久化，执行、答案验证、交付三类状态分离。限制：源码采用非商业许可，商业使用需书面许可。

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

- MCP 工具连接：本地 stdio 与远程 Streamable HTTP 服务器均可接入
- RAG 知识库导入手册/FAQ 并在回答中引用来源
- 执行状态、答案验证状态、交付状态三类事实分离展示
- Bubblewrap/Seatbelt 进程隔离与多渠道账号绑定

## 适用场景

- 在树莓派或家用服务器上自托管一个 AI agent
- 导入自己的手册和 FAQ 让 agent 检索回答并给出出处
- 通过微信/飞书/Telegram 与同一账号的 agent 对话

## 场景标签

`RAG` `Agent 框架` `文档问答` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: MatrixCoreX develops this self-hosted AI agent platform in Rust for Raspberry Pi, Ubuntu, and macOS. The project nam
> L9: Connect external tools through the Model Context Protocol (MCP) and import your own documents into a retrieval-augme
> L29: - **MCP tool connections.** In **Models → External tool servers**, connect a local stdio server or a remote Streama

## 星数曲线

```mermaid
xychart-beta
    title "MatrixCoreX/RustClaw 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-09", "2026-12-19"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-25 26 → 2026-12-19 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6201f98aa1e4` · [字段定义](../../DATASET.md)*
