# zb-ss/servonaut

⭐ 33 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/zb-ss/servonaut) · [官网](https://servonaut.dev) · 个人维护

**服务器运维 TUI：在一个界面管理多云主机并内置 AI 助手**

面向 AWS EC2、OVHcloud、Hetzner Cloud 及任意 SSH 主机的终端 UI 与 CLI 工具：统一列出服务器、双面板文件传输、SSH 连接、控制台命令与日志跟踪。内置 AI 聊天面板与 97 个工具的 MCP 服务器，供 Claude Code、Cursor 等编码代理接入，通过 guard 级别（standard/readonly/dangerous）限制代理权限，并将每次调用写入审计日志。本产品用 MIT 许可开源，无需账号即可运行；可选的 Servonaut Cloud 账户增加同步、托管 AI 与监控功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个列表聚合 AWS/OVH/Hetzner 与自定义 SSH 服务器
- 内置 MCP 服务器（97 个工具）与三级 guard 权限及 jsonl 审计日志
- 支持自选模型后端：OpenAI、Anthropic、Gemini 或本地 Ollama
- SSH 密钥库、Bitwarden 集成与数据库凭据保管

## 适用场景

- 在一个终端里查看和操作分布在不同云厂商的服务器
- 让编码代理通过 MCP 安全地执行服务器巡检与命令
- 在 CI 或 cron 中用脚本化 CLI 完成运维任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A terminal UI and CLI for AWS, Hetzner, OVHcloud and any SSH host. List every server in one place; connect, move fil
> L185: Servonaut includes an MCP server with 97 tools. Some appear only when the matching provider is configured. Install

## 星数曲线

```mermaid
xychart-beta
    title "zb-ss/servonaut 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-20", "2026-12-08"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-08 32 → 2026-12-08 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6e52208782c3` · [字段定义](../../DATASET.md)*
