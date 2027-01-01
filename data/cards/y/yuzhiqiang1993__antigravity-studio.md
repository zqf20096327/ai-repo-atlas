# yuzhiqiang1993/antigravity-studio

⭐ 117 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yuzhiqiang1993/antigravity-studio) · [官网](https://yuzhiqiang1993.github.io/antigravity-studio/) · 个人维护 · 中文 README

**Google Antigravity 的本地 BYOK 网关与悬浮 HUD 工具**

本地运行的 Go 桌面应用，为 Antigravity App/IDE/CLI/VS Code 四类客户端提供 BYOK 网关与 Composer HUD：接入 OpenAI/Anthropic/Gemini/DeepSeek/Ollama/vLLM 等 34 个预设模型通道，聊天中途切换模型不丢失上下文，提供配额显示、速度与上下文窗口分解、本地账号保险库与可选多账号池调度、跨客户端会话搜索与费用统计，100% 本地无中继服务器。提供 brew/安装包安装，支持 studioctl+MCP 让 AI 助手代为安装调试。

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

- BYOK 接入 34 个模型预设（含本地 Ollama/LM Studio/vLLM），中途换模型不丢上下文
- Composer HUD 显示路由、配额、TTFT/TPS 与上下文窗口分解
- 本地账号保险库与多账号池调度（Failover/轮询等策略）
- 纯 Go 原生桌面应用，10 种 UI 语言，100% 本地无中继

## 适用场景

- 在 Antigravity 中使用 DeepSeek/Ollama 等自有模型通道
- 管理多个 Gemini/Claude 账号并自动在配额间调度切换
- 查看各客户端的会话、缓存命中与开销统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Local BYOK Gateway & Composer HUD for Google Antigravity — App, IDE, CLI, and VS Code.**
> L24: - **Bring your own models into native Antigravity (BYOK)** — Plug OpenAI, Anthropic, Gemini, Vertex AI (service acc
> L27: - **All four clients, cross-client analytics & AI self-setup** — Auto-detects Antigravity App, IDE, CLI, and the VS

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6dfaf8320c3e` · [字段定义](../../DATASET.md)*
