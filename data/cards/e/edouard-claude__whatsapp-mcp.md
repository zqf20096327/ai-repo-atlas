# edouard-claude/whatsapp-mcp

⭐ 10 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/edouard-claude/whatsapp-mcp) · [官网](https://github.com/edouard-claude/whatsapp-mcp) · 个人维护

**给 AI agent 接入个人 WhatsApp 的 MCP 服务器（39 工具）**

由 Rust MCP 服务器与 Go whatsmeow 桥接组成的 WhatsApp MCP 服务器：提供 39 个工具（收发、回复、编辑、群组管理、媒体读取）、资源订阅实时通知、5 个 prompt、SQLite 全文检索与多账号管理。消息以原始 protobuf 落库、至少一次写入保证不丢；无内置 AI，转录/摘要交给宿主模型。以两个静态二进制分发，无需 Python，数据本地保存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个 MCP 工具覆盖读取、发送、媒体、群组与账号管理
- resources/subscribe 实时推送新消息通知
- SQLite 存储 + 全文检索，多账号支持（8 位配对码）
- 两个静态二进制，无 Python、无 CGO、无运行时依赖

## 适用场景

- 让 Claude Code/Claude Desktop 等宿主读写和检索我的 WhatsApp 会话
- agent 自动整理每日消息摘要与待办事项
- 多号码统一由一个 MCP 服务器管理

## 场景标签

 · 领域:AI 基础设施/MCP 工具

## 证据(README 行号)

> L3: **A full-featured Model Context Protocol server for WhatsApp.**
> L11: Give an AI agent your WhatsApp: read and search every conversation, send and reply,
> L40: |**Agnostic**|no AI inside: transcription, image description and summaries are the host model's job|

## 星数曲线

```mermaid
xychart-beta
    title "edouard-claude/whatsapp-mcp 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-11-14"]
    y-axis "stars" 2 --> 5
    line [3, 4]
```

2026-11-08 3 → 2026-11-14 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2c4b6e9175d6` · [字段定义](../../DATASET.md)*
