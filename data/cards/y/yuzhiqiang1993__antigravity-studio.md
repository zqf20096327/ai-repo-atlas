# yuzhiqiang1993/antigravity-studio

⭐ 117 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**Antigravity 本地桌面工具：账号/会话管理与外部模型接入**

面向 Antigravity 用户（App/IDE/CLI/VS Code 扩展）的本地桌面应用，功能覆盖账号保管与隔离浏览器绑定、多账号配额追踪与自动切换、本地网关（127.0.0.1:8321）将外部模型接入原生 Antigravity 模型选择器、用量统计与日志、Composer HUD、主题商店、跨设备备份与可选端到端加密同步。提供 studioctl CLI 与 SKILL.md/MCP 供 AI 助手代为安装与诊断。本地运行，无中继服务器。提供 macOS/Windows/Linux 安装包与 10 种 UI 语言。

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

- 内置 34 个 provider 预设，将 OpenAI/Anthropic/Gemini/DeepSeek 及本地 Ollama、LM Studio、vLLM 接入原生 Antigravity
- 本地账号保管库与按账号隔离的浏览器配置（密码、2FA、代理、指纹）
- 多账号配额追踪与 Failover/Sticky Session/Load Balancing 自动切换
- studioctl CLI + SKILL.md/MCP 一键安装，可交给 AI 助手完成安装与排障

## 适用场景

- 管理多个 Google 账号并在限额时自动切换
- 在原生 Antigravity 中使用 DeepSeek、Ollama 等自有模型且保留上下文
- 跨设备同步账号、浏览器配置与 BYOK 路由策略
- 把安装与排障交给 AI 编码助手代为执行

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: A local desktop companion for Antigravity: manage account credentials & isolated browsers, plug external or local mo
> L40: - **Plug other models into native Antigravity—without losing context**: Add OpenAI, Anthropic, Gemini, Vertex AI (d
> L42: - **Covers all four clients**: Detects Antigravity App, Antigravity IDE, Antigravity CLI, and the VS Code extension

## 星数曲线

```mermaid
xychart-beta
    title "yuzhiqiang1993/antigravity-studio 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 53 --> 122
    line [58, 60, 62, 67, 71, 76, 79, 80, 81, 82, 83, 85, 91, 95, 97, 104, 106, 107, 109, 111, 116, 117]
```

2026-12-02 58 → 2026-12-31 117（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bcde81aa7ebb` · [字段定义](../../DATASET.md)*
