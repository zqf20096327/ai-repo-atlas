# yuzhiqiang1993/antigravity-studio

⭐ 117 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**为 Google Antigravity 四类客户端提供本地网关与 BYOK 模型接入的桌面应用**

本地运行的 Go 原生桌面网关，为 Antigravity App/IDE/CLI/VS Code 四类客户端提供 127.0.0.1 回环代理：将 OpenAI、Anthropic、Gemini、DeepSeek、Ollama 等 34 种预设模型接入原生模型选择器，切换模型不丢失上下文。附带 Composer HUD（配额/速度/上下文分解）、本地账户保险库（密码/TOTP/隔离浏览器配置）、可选多账户池调度、跨客户端会话搜索与用量统计。支持 Homebrew/GitHub Releases 安装，构建未经公证/签名，首次启动需手动处理系统警告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 种 BYOK 模型预设 + Custom，接入 Antigravity 原生模型选择器，中途切换不丢上下文
- 本地 Account Vault：密码、实时 TOTP、按账户隔离的浏览器配置，可选多账户池调度
- 纯 Go + MyGo 原生 UI（无 WebView2），Composer HUD 显示路由/配额/TTFT/TPS
- 一键安装 studioctl CLI + SKILL.md / MCP，交由 AI 助手完成安装与调试

## 适用场景

- 在 Antigravity 中使用自有 API key 或本地 Ollama 模型
- 跨 Gemini 与 Claude 配额做多账户自动切换与调度
- 追踪各客户端的用量、花费与缓存命中率
- 用 AI 编码助手代为完成安装与配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Local desktop gateway and companion for Google Antigravity — App, IDE, CLI, and VS Code.**
> L24: - **Bring your own models into native Antigravity (BYOK)** — Plug OpenAI, Anthropic, Gemini, Vertex AI (service acc
> L51: |**AI Control Plane**|One-click install of `studioctl` CLI + `SKILL.md` (Antigravity, Claude Code, Codex, Cursor) o

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 53 --> 122
    line [58, 60, 62, 67, 71, 76, 79, 80, 81, 82, 83, 85, 91, 95, 97, 104, 106, 107, 109, 111, 116, 117, 117]
```

2026-12-03 58 → 2027-01-01 117（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8bbe88e3829f` · [字段定义](../../DATASET.md)*
