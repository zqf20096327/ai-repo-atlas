# BugraAkdemir/memo

⭐ 10 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/BugraAkdemir/memo) · [官网](https://memocpp.com)

**本地优先的个人 AI 助手：长期记忆留在本机并可代为操作**

Go + Flutter 构建的桌面 AI 助手，所有对话嵌入本地向量库（SQLite + sqlite-vec + FTS5）实现跨会话长期记忆，支持运行 llama.cpp 本地模型或接入用户自己的云端订阅。内置 40+ 个工具（文件、shell、邮件、日历、WhatsApp/Telegram）在权限门控沙箱中执行，每步操作先请求用户批准。默认离线可用，提供一键屏蔽云模型、记忆可查看修正、项目级独立记忆等机制，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 RAG 长期记忆：SQLite + sqlite-vec 索引，无云向量库
- 40+ 内置工具的权限门控沙箱 Agent，每步先批准、可撤销
- 邮件注入防护与秘密信息外发扫描
- 通过 MCP 一键接入 Claude Code、Cursor、Zed 等编码代理

## 适用场景

- 在本地保存数周对话记忆的个人 AI 问答
- 让 Agent 代为编辑文件、运行命令并逐步审批
- 通过 WhatsApp/Telegram 远程与助手交互并处理邮件

## 场景标签

`AI 助手` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Runs on **your** machine · remembers weeks of conversation · gets ready before you ask · and actually **does** thin
> L42:  Every chat is embedded into a local vector database. Mention a project from three weeks ago and the context is alr
> L118: **Immortal RAG memory.** Every exchange is embedded into a vector and stored in SQLite with `sqlite-vec` ANN index

## 星数曲线

```mermaid
xychart-beta
    title "BugraAkdemir/memo 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6746252e0f34` · [字段定义](../../DATASET.md)*
