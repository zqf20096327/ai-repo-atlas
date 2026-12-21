# Stravia-AI/StraviaPlatform

⭐ 129 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Stravia-AI/StraviaPlatform) · [官网](https://www.stravia.cn/) · 组织维护 · 中文 README

**面向 AI 编码客户端的本地自托管网关：统一接入、路由与可观测**

以 Rust 编写的本地自托管 agent 基础设施：为 Claude Code、Codex CLI、Gemini CLI、OpenCode 等客户端提供 127.0.0.1 单一端点，做协议转换、路由、故障转移、密钥替换保护（461 条离线规则）、限额与请求追踪。模型供应商以 Wasm 插件形式接入；内置读取、搜索、媒体理解/生成等平台工具。提供 Tauri 桌面应用、无头服务二进制与容器部署，默认 SQLite，团队可用 PostgreSQL+Redis。Pre-1.0，配置与数据库兼容性可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单端点接入四种 AI 编码客户端，保留各自原生协议并自动转换/路由/故障转移
- 461 条离线规则检测并替换出站文本中的密钥，回答与工具调用时还原
- 模型供应商以 wasm32-wasip2 Wasm 组件运行，支持官方目录、第三方签名目录与离线导入
- OpenAI/Anthropic/Gemini/Open Responses 多协议端点，保留跨协议工具调用与用量上报

## 适用场景

- 为多个 AI 编码客户端提供统一的本地模型接入与密钥管理
- 配置多上游优先级路由与自动故障转移
- 在本地追踪模型请求、重试与工具执行的完整记录
- 在出站模型请求中保护 API 密钥等敏感凭证

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Local-first agent infrastructure — one endpoint for every AI client.**
> L23: Stravia is local, self-hostable **agent infrastructure** for developers using AI coding clients or building agent-p
> L36: - **Drop-in endpoint for AI coding clients** — Point Claude Code, Codex CLI, Gemini CLI, or OpenCode at `127.0.0.1:

## 星数曲线

```mermaid
xychart-beta
    title "Stravia-AI/StraviaPlatform 星数(近 20 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 11 --> 139
    line [21, 22, 42, 64, 70, 72, 85, 90, 95, 99, 101, 103, 107, 115, 117, 119, 120, 126, 129, 129]
```

2026-11-22 21 → 2026-12-21 129（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `93a6eeb6d827` · [字段定义](../../DATASET.md)*
