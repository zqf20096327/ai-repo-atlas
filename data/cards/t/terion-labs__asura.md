# terion-labs/asura

⭐ 12 · C# · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/terion-labs/asura) · [官网](https://asura.sh/) · 组织维护

**开发者的 AI 集成桌面终端工作区：集成 agent、浏览器与运维面板**

基于 .NET/Avalonia 的原生桌面终端应用，单窗口整合终端（Ghostty 引擎）、内嵌 Chromium 浏览器、数据库/Redis/Docker/Kubernetes 面板、文件管理、Git 图形界面与系统监控，面板可本地或经 SSH 操作远程主机。内置 AI agent 在本地进程内运行，通过 SSH 读取终端输出并模拟真实按键，可操作 TUI 与交互式向导；提供 per-capability 审批权限、按键即收回控制权、无障碍树语义浏览、密钥掩码与 MCP 服务器接入。目前处于早期 alpha，Windows 版本尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- AI agent 本地运行，经标准 SSH 操控远程主机，远程零部署
- 按能力分级的审批权限（Off/Ask/Auto/Full Access）与按键即收回 agent 输入权
- Bring your own model：支持 Anthropic、OpenAI、DeepSeek、Ollama 及任意 OpenAI 兼容端点
- 终端/浏览器/数据库/Docker/K8s/Git 等面板共享主机选择器，可对接远程 SSH

## 适用场景

- 在一个窗口里管理终端、远程服务器、容器与数据库
- 让 AI agent 通过 SSH 操作远程主机上的 TUI 工具与安装向导
- 直接在浏览器面板中打开远程 localhost 端口而无需手动端口转发
- 按工作区隔离网络并绑定 VPN/代理/Tailscale 出口

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Asura is a native desktop terminal workspace with an integrated AI agent, embedded browser, and developer tools. One
> L20: - **Browse remote localhost directly.** When a dev server runs on a remote server at `localhost:3000`, open a brows
> L31: - **Bring your own model.** Asura supports Anthropic, OpenAI, xAI, DeepSeek, Moonshot AI, OpenRouter, GitHub Copilo

## 星数曲线

```mermaid
xychart-beta
    title "terion-labs/asura 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-11-30 12 → 2026-12-29 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `978e5266ce2a` · [字段定义](../../DATASET.md)*
