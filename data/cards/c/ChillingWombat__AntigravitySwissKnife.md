# ChillingWombat/AntigravitySwissKnife

⭐ 21 · Go · MIT · 推送 2026-11-18 · [GitHub](https://github.com/ChillingWombat/AntigravitySwissKnife) · 个人维护

**Google Antigravity 的跨平台桌面伴侣工具：账号切换、模型网关与远程控制**

面向 Antigravity 2.0（CLI 与 VS Code 扩展）用户的桌面应用与后台守护进程，提供多账号切换（基于 OS keyring 的 OAuth token 轮换与硬件标识虚拟化）、自定义模型网关（BYOK 接入多家 API 与本地 Ollama，零代理架构）、反向代理远程控制（Cloudflare/Tailscale 隧道）、内置 OAuth 2.0/2.1 MCP 授权服务器、实时 token 监控与计费估算，以及 Preview Browser、File Explorer、GitHub Workspace 等增强面板。提供 Linux/Windows/macOS 安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 账号切换器：OS keyring 中轮换 OAuth refresh token 并按账号虚拟化硬件标识
- 自定义模型网关：BYOK 接入 Anthropic、OpenAI、Google AI Studio、DeepSeek、Vertex AI 与本地 Ollama
- 远程控制：反向代理 Web App，支持 Cloudflare/Tailscale 等 4 种隧道模式与 PIN/App Password 认证
- 内置 RFC 9728/8414/7591 兼容的 OAuth MCP 授权服务器（PKCE）

## 适用场景

- 在多台设备上通过隧道远程访问本地 Antigravity 会话
- Gemini 配额不足时切换到自备 API key 或本地模型作为备用
- 管理和监控多个 Antigravity 账号与 token 用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Cross-platform desktop companion and background daemon for Google Antigravity.
> L17: Antigravity Swiss Knife is a cross-platform desktop companion and background daemon for Antigravity 2.0, CLI and VS
> L35: - **Zero-Proxy Model Routing**: Bring-Your-Own-Key integration for Anthropic, OpenAI, Google AI Studio, DeepSeek, G

## 星数曲线

```mermaid
xychart-beta
    title "ChillingWombat/AntigravitySwissKnife 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-25 20 → 2026-12-24 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ab46df6624f2` · [字段定义](../../DATASET.md)*
