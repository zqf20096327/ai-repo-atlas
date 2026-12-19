# zb-ss/servonaut

⭐ 33 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zb-ss/servonaut) · [官网](https://servonaut.dev) · 个人维护

**给运维/开发者的服务器管理 TUI，内置 AI 助手与 MCP 服务器**

一个终端 UI 和 CLI，用于在统一列表中管理 AWS EC2、OVHcloud、Hetzner Cloud 及任意自定义 SSH 主机，支持 SSH 连接、双窗格文件传输、命令执行、日志跟踪与实时资源监控。通过内置 AI 助手和本地 MCP 服务器把同一套工具暴露给 AI agent，提供 standard/readonly/dangerous 三级 guard 控制与 JSONL 审计日志。MIT 协议开源，无需账号即可使用；可选 Servonaut Cloud 账号增加同步、托管 AI 与监控功能，部分功能按 Solo/Teams 计划提供。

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

- 内置本地 MCP 服务器，支持 Claude、Cursor 等编码 agent 一键接入（stdio 与 Streamable HTTP）
- guard 三级权限控制（standard/readonly/dangerous）与全部调用审计日志
- 自选模型后端：OpenAI、Anthropic、Gemini 或本地 Ollama，本地无需 API key
- 支持本地语音输入与语音回复（可选 extras）

## 适用场景

- 在一个终端里统一查看和连接多家云厂商的服务器
- 让 AI agent 在权限控制下执行服务器诊断与运维操作
- 审计 agent 对服务器做过的每一次调用
- 在 CI 机器上用无 TUI 的 CLI 与 MCP 服务器管理服务器

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A terminal UI and CLI for AWS, Hetzner, OVHcloud and any SSH host. List every server in one place; connect, move fil
> L154: - **Servonaut AI** *(Solo+)*: a hosted assistant for your fleet with no local API key. Commands need your confirma
> L185: Servonaut includes a local MCP server for inventory, diagnostics and server

## 星数曲线

```mermaid
xychart-beta
    title "zb-ss/servonaut 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-20 33 → 2026-12-19 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `afbd79cec8e8` · [字段定义](../../DATASET.md)*
