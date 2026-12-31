# vicentereig/whatsapp-cli

⭐ 215 · Go · 推送 2026-12-29 · [GitHub](https://github.com/vicentereig/whatsapp-cli) · [官网](https://oss.vicente.services/whatsapp-cli/) · 个人维护

**给 Codex/Claude 等 AI 工具接入 WhatsApp 的命令行工具**

基于 WhatsApp Web 多设备协议的独立 CLI，通过 QR 码认证后可持续同步消息到本地 SQLite 数据库，支持收发文本消息、搜索聊天与联系人、群组消息和媒体附件下载；所有命令返回结构化 JSON，便于脚本与 AI 工具（如 Codex、Claude Code）解析调用。单个编译二进制约 21MB，无运行时依赖，会话约 20 天有效。限制：send 仅支持文本消息，不下载媒体内容本体，仅存元数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件二进制，全部命令返回结构化 JSON
- QR 码认证，会话自动重连约 20 天
- 消息、联系人、群组本地 SQLite 存储与搜索
- 提供 Homebrew、预编译二进制、go install 等多种安装方式

## 适用场景

- 在 shell 脚本或 cron 任务中自动化收发 WhatsApp 消息
- 让 Codex/Claude Code 等工具读取和操作 WhatsApp 会话
- 导出并分析 WhatsApp 聊天记录
- 在 WhatsApp 之上构建自定义工具

## 场景标签

 · 领域:开发者工具/消息自动化

## 证据(README 行号)

> L16: WhatsApp CLI is a standalone command-line tool for WhatsApp. It uses the WhatsApp Web multidevice protocol. Every c
> L19: - **AI Integration**: Codex, Claude Code, GPT-based tools

## 星数曲线

```mermaid
xychart-beta
    title "vicentereig/whatsapp-cli 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 210 --> 216
    line [211, 212, 214, 213, 214, 215, 215]
```

2026-12-02 211 → 2026-12-31 215（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `752f74535dfa` · [字段定义](../../DATASET.md)*
