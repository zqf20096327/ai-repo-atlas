# DaniSaFernandes/onyx

⭐ 4 · PowerShell · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/DaniSaFernandes/onyx) · 个人维护 · 中文 README

**面向 Windows 用户的零 Docker 本地 AI 工作室，搭配 Ollama 使用**

Onyx 是一个在 Windows 10/11 上原生运行的本地 AI 工作室，仅需 PowerShell 5.1 与 Ollama 即可运行，无需 Docker、Python 虚拟环境或数据库。启动时自动检测 GPU/VRAM/RAM 并按硬件档位推荐官方 Ollama 模型，支持一键拉取。提供聊天 UI、iOS PWA、Tailscale 远程访问、Guest PIN 隔离（403 RBAC），以及可选的 29 工具 PC Agent（含 MCP、本地 RAG、快照撤销）。安装方式为下载 release zip 或 git clone 后双击 .bat。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 硬件自动检测并按 5 档推荐匹配的 Ollama 模型，一键安装
- Guest PIN 模式强制 403 RBAC，仅开放聊天功能
- 可选 PC Agent 提供 29 个原生工具与 HTTP/SSE 及 stdio MCP
- iOS Safari 添加到主屏即成独立 PWA，Tailscale HTTPS 远程访问

## 适用场景

- 在无 Docker/Node 环境的 Windows 电脑上运行本地 LLM 聊天界面
- 通过 Tailscale 和 iPhone 在外出时远程访问家中 PC 的本地模型
- 让 PC Agent 在计划/确认模式下安全执行文件编辑与 PowerShell 任务

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: Most self-hosted LLM UIs require Docker, Python virtual environments, Node build steps, or databases. **Onyx** runs
> L66:  - Per-chat atomic storage (`data/chats/<id>.json`), `GET /api/chats?meta=1` & `GET /api/chat?id=...`, `POST /api/b

## 星数曲线

```mermaid
xychart-beta
    title "DaniSaFernandes/onyx 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b68892067958` · [字段定义](../../DATASET.md)*
