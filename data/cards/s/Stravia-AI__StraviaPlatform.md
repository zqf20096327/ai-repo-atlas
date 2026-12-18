# Stravia-AI/StraviaPlatform

⭐ 126 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Stravia-AI/StraviaPlatform) · [官网](https://www.stravia.cn/) · 组织维护 · 中文 README

**给 AI 编码客户端统一接入点与路由/凭据保护的本地自托管网关**

面向使用 AI 编码客户端或构建 agent 应用的开发者：客户端保持 OpenAI/Anthropic/Gemini 原生协议，指向单一本地监听端口（127.0.0.1:23471），平台负责协议转换、优先级路由与故障转移、平台侧工具执行、按 key 的用量与花费控制、以及出站请求中的密钥替换与还原（461 条离线规则）。以 Rust 编写，提供 Tauri 桌面应用、Docker 容器或无头服务器二进制；默认 SQLite，团队可用 PostgreSQL+Redis。Pre-1.0 阶段，配置格式与数据库兼容性可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种客户端协议的统一端点与跨协议转换、自动故障转移
- 平台侧运行的工具（文件读取/网页搜索/媒体理解与生成）经 POST /mcp 或透明注入提供
- 本地凭据保护：461 条离线规则检测替换密钥，答案与工具调用中还原
- 按 key 的模型绑定、RPM/花费限额与实时请求记录画布

## 适用场景

- 让 Claude Code/Codex CLI 等客户端共用一个本地网关接入多家模型
- 多个上游账号间做优先级路由与自动故障转移
- 在出站模型请求中自动掩码 API 密钥等敏感凭据
- 团队内做按 key 的花费与 RPM 控制、请求可观测性

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L23: Stravia is local, self-hostable **agent infrastructure** for developers using AI coding clients or building agent-p
> L36: - **Drop-in endpoint for AI coding clients** — Point Claude Code, Codex CLI, Gemini CLI, or OpenCode at `127.0.0.1:
> L104: Built-in and plugin-backed support for **OpenAI** *(incl. Codex OAuth)*, **Anthropic** *(API key; Claude Pro/Max s

## 星数曲线

```mermaid
xychart-beta
    title "Stravia-AI/StraviaPlatform 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 11 --> 136
    line [21, 22, 42, 64, 70, 72, 85, 90, 95, 99, 101, 103, 107, 115, 117, 119, 120, 126]
```

2026-11-19 21 → 2026-12-18 126（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `42d4118bf60f` · [字段定义](../../DATASET.md)*
