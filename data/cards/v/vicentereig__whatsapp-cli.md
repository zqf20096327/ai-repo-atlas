# vicentereig/whatsapp-cli

⭐ 214 · Go · 推送 2026-12-23 · [GitHub](https://github.com/vicentereig/whatsapp-cli) · [官网](https://oss.vicente.services/whatsapp-cli/) · 个人维护

**把 WhatsApp 消息收发接入 codex/claude 等 AI 编码工具的 CLI**

Go 编写的独立命令行工具，基于 WhatsApp Web 多设备协议接入 WhatsApp。扫码认证后可持续同步消息到本地 SQLite 数据库，支持发送文本消息、列出与搜索消息、搜索联系人、群聊收发、下载媒体附件；所有命令返回结构化 JSON，便于脚本与 AI 工具解析。需持有活跃 WhatsApp 账号的手机，会话约 20 天需重新扫码；不下载媒体本体，仅存元数据。提供 Homebrew、预编译二进制、源码与 go install 四种安装方式。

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

- 单二进制 21MB、零运行时依赖，所有命令输出结构化 JSON
- 扫码认证持久会话（约 20 天自动重连），本地 SQLite 存储、无云依赖
- 支持消息收发/搜索、群聊、联系人检索与媒体附件下载
- 预编译产物附 SHA-256 校验与 Sigstore cosign 签名

## 适用场景

- 让 Codex/Claude Code 等 AI 编码工具代为读写 WhatsApp 消息
- 用 shell 脚本、cron 或 CI/CD 自动化发送 WhatsApp 通知
- 导出并分析 WhatsApp 聊天记录

## 场景标签

 · 领域:通讯消息/开发者工具

## 证据(README 行号)

> L16: WhatsApp CLI is a standalone command-line tool for WhatsApp. It uses the WhatsApp Web multidevice protocol. Every c
> L19: - **AI Integration**: Codex, Claude Code, GPT-based tools

## 星数曲线

```mermaid
xychart-beta
    title "vicentereig/whatsapp-cli 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 207 --> 215
    line [208, 209, 210, 211, 212, 214, 213, 214]
```

2026-11-26 208 → 2026-12-25 214（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0b6bf7f97556` · [字段定义](../../DATASET.md)*
