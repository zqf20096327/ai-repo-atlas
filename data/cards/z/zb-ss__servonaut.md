# zb-ss/servonaut

⭐ 33 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zb-ss/servonaut) · [官网](https://servonaut.dev) · 组织维护

**在单一 TUI 中管理多云与 SSH 服务器的运维工具，内置 AI 助手**

面向 SRE 与运维人员的终端 UI 与 CLI：把 AWS EC2、OVHcloud、Hetzner、Google Cloud 及任意 SSH 主机的服务器汇总为一个可搜索列表，支持 SSH 连接、双栏文件传输、命令控制台、日志跟随、资源监控与 IP 封禁等操作。AI 部分包括内置聊天面板（可配置 OpenAI/Anthropic/Gemini/Ollama）、日志分析、语音输入输出，以及本地 MCP 服务器，让外部 agent 以分级守护（standard/readonly/dangerous）调用同一套运维工具并留有审计日志。通过 PyPI/pipx 与安装脚本分发，另有桌面应用预览版；可选 Servonaut Cloud 账号提供同步、托管 AI 与监控。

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

- AWS/Hetzner/OVH/GCP 与自定义 SSH 主机的统一列表与多账号管理
- 本地 MCP 服务器带守护级别与 jsonl 审计日志，可一键装入 Claude/Cursor 等编码代理
- SSH 密钥库、SSH 证书、Bitwarden 集成与数据库凭据保险库
- 语音输入/播报与本机处理的语音对话（可选扩展）

## 适用场景

- 把分散在多家云商的服务器汇总到一个终端界面统一巡检和操作
- 让 Claude Code/Cursor 等编码代理通过 MCP 安全执行服务器诊断与运维命令
- 用 AI 助手分析服务器日志并按需语音对话
- 在 CI 或无终端会话的机器上用 CLI 脚本化执行运维任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A terminal UI and CLI for AWS, Hetzner, OVHcloud, Google Cloud and any SSH host. List every server in one place; con
> L157: - **Servonaut AI** *(Solo+)*: a hosted assistant for your fleet with no local API key. Commands need your confirma
> L188: Servonaut includes a local MCP server for inventory, diagnostics and server

## 星数曲线

```mermaid
xychart-beta
    title "zb-ss/servonaut 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-03 33 → 2027-01-02 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c634047fe300` · [字段定义](../../DATASET.md)*
