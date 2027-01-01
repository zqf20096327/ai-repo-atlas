# aw742/Agent-email

⭐ 4 · Python · MIT-0 · 推送 2026-12-16 · [GitHub](https://github.com/aw742/Agent-email) · [官网](https://axelwinter.com/) · 个人维护

**给 AI agent 配独立邮箱的零依赖 Python 邮件客户端**

单一 Python 脚本实现的 agent 邮箱客户端，仅用标准库（smtplib/imaplib 等），通过 Gmail 应用密码走 SMTP/IMAP 收发邮件，无需 OAuth 与 Google Cloud 项目。提供 send/read/search/reply、iCal 日历只读读取与 .ics 会议邀请。可包装为 MCP server 供任意 MCP 应用接入，也可作为 OpenClaw skill 安装。密钥经 env/.env/系统钥匙串管理，Mnemon 记忆集成默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单脚本零依赖，仅 Python 标准库，无需 pip install
- 以 MCP server（stdio JSON-RPC）供 Claude Desktop/Cursor 等接入
- 任意 SMTP/IMAP 邮箱可用，Gmail 为默认
- 密钥优先级：进程 env → 可选钥匙串 → .env

## 适用场景

- 让 agent 拥有自己的邮箱收发邮件与会议邀请
- 在混合人机工作群组中作为 agent 通信通道
- 通过 MCP 把邮件工具接入桌面 AI 应用

## 场景标签

 · 领域:AI agent 工具/基础设施

## 证据(README 行号)

> L5: One script, zero dependencies (Python stdlib only), no OAuth, no Google Cloud project. If your agent just needs to s
> L60: ## As an MCP server (any MCP app)

## 星数曲线

```mermaid
xychart-beta
    title "aw742/Agent-email 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `dd5d33ccb035` · [字段定义](../../DATASET.md)*
