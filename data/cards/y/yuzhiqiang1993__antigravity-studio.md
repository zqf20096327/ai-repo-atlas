# yuzhiqiang1993/antigravity-studio

⭐ 118 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**为 Google Antigravity 客户端提供本地 BYOK 模型网关与 HUD**

以本地 Go 原生桌面应用形式运行，为 Antigravity App/IDE/CLI/VS Code 四类客户端提供 127.0.0.1 回环代理网关：将 OpenAI、Anthropic、Gemini、DeepSeek、Ollama 等 34 个预置提供商接入原生模型选择器，对话中切换模型不丢失上下文。附带 Composer HUD（路由、配额、TTFT/TPS、上下文窗口）、本地账户保险库与可选多账户池调度、跨客户端会话检索与花费统计、端到端加密备份同步。未经商业签名，首启需按平台说明放行。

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

- 本地 BYOK 网关：34 个提供商预置 + Custom，接入原生模型选择器
- 对话中切换模型不丢失上下文，可按角色路由 subagent/PolicyGuardian 到本地或低价模型
- 本地账户保险库：密码、实时 TOTP 2FA、隔离浏览器配置，可选多账户池调度
- 一键安装 studioctl + SKILL.md/MCP，由 AI 助手完成安装与调试

## 适用场景

- 在 Antigravity 中使用 DeepSeek/Ollama 等自有模型而不丢上下文
- 管理多个 Google 账户并在 5 小时/每周配额间自动切换
- 跟踪多客户端的 token 花费、缓存命中率与路由轨迹
- 跨设备端到端加密同步账户与 BYOK 规则

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Local BYOK Gateway & Composer HUD for Google Antigravity — App, IDE, CLI, and VS Code.**
> L24: - **Bring your own models into native Antigravity (BYOK)** — Plug OpenAI, Anthropic, Gemini, Vertex AI (service acc
> L130:                        ▼  Local requests to 127.0.0.1:8321 (loopback-only, configurable)

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 55 --> 122
    line [60, 62, 67, 71, 76, 79, 80, 81, 82, 83, 85, 91, 95, 97, 104, 106, 107, 109, 111, 116, 117, 117]
```

2026-12-04 60 → 2027-01-02 117（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c528610d666a` · [字段定义](../../DATASET.md)*
