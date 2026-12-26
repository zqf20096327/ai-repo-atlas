# zb-ss/servonaut

⭐ 33 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zb-ss/servonaut) · [官网](https://servonaut.dev) · 个人维护

**运维人员的统一服务器管理 TUI，内置 AI 助手与 MCP 服务器**

面向 AWS EC2、Hetzner、OVHcloud 与任意 SSH 主机的终端 UI 与 CLI：单一列表汇总服务器，支持 SSH 连接、双栏文件传输、控制台命令、日志跟踪、资源监控、SSH 密钥库与 IP 封禁等运维操作。AI 部分：内置聊天面板用于查询与日志分析，可配置 OpenAI/Anthropic/Gemini/Ollama 作为后端；并提供本地 MCP 服务器，将同一套工具暴露给编码代理，配三档 guard 级别与 jsonl 审计日志。通过 pipx/安装脚本分发，另有桌面预览版。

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

- 单列表管理 AWS/Hetzner/OVH/自定义服务器，支持每供应商多账户
- 内置 MCP 服务器，标准/只读/dangerous 三档 guard 级别与审计日志
- AI 后端可选 OpenAI、Anthropic、Gemini 或本地 Ollama
- 双栏文件传输、SSH 跳板、密钥库与 Bitwarden/密钥管理

## 适用场景

- 在一个终端里集中管理多云与自有服务器
- 让 Claude Code/Cursor 等代理通过 MCP 执行服务器运维
- 查看日志并让 AI 分析报错
- 为团队共享服务器记忆与代理权限规则

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A terminal UI and CLI for AWS, Hetzner, OVHcloud and any SSH host. List every server in one place; connect, move fil
> L155: - **Servonaut AI** *(Solo+)*: a hosted assistant for your fleet with no local API key. Commands need your confirma
> L186: Servonaut includes a local MCP server for inventory, diagnostics and server

## 星数曲线

```mermaid
xychart-beta
    title "zb-ss/servonaut 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-27 33 → 2026-12-26 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9507d55fa048` · [字段定义](../../DATASET.md)*
