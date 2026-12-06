# Stravia-AI/StraviaPlatform

⭐ 103 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Stravia-AI/StraviaPlatform) · [官网](https://www.stravia.cn/) · 组织维护 · 中文 README

**本地自托管的 AI 客户端统一网关：接入、路由、观测一站管理**

面向使用 AI 编码客户端或构建 agent 应用的开发者：将 Claude Code、Codex CLI、Gemini CLI、OpenCode 等客户端指向单一本地端点，提供协议转换（OpenAI/Anthropic/Gemini 互转）、优先级分层路由与故障转移、平台执行的内置工具（读取/网页搜索/媒体理解与生成）、461 条离线规则实现的本地凭据脱敏与还原、按 Key 的限流与消费控制、实时请求记录与调试包导出。以 Tauri 桌面应用或无头服务器二进制/容器分发，默认 SQLite，团队可配 PostgreSQL+Redis。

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

- 单一本地端点为多种 AI 客户端提供协议转换、路由与自动故障转移
- 461 条离线规则实现出站凭据检测、占位符替换与端到端还原
- 平台工具经 POST /mcp 暴露或按 Key 透明注入，带硬性预算限制
- 模型供应商以 Wasm 插件形式运行，支持离线导入与签名校验

## 适用场景

- 统一管理多个 AI 编码客户端的模型接入与上游路由
- 本地保护 API key/凭据不出明文地发给第三方服务
- 观测每个请求的模型调用、重试、故障转移与工具执行
- 为团队配置按 Key 的限流、消费额与模型绑定

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Local-first agent infrastructure — one endpoint for every AI client.**
> L23: Stravia is local, self-hostable **agent infrastructure** for developers using AI coding clients or building agent-p

## 星数曲线

```mermaid
xychart-beta
    title "Stravia-AI/StraviaPlatform 星数(近 15 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 3 --> 112
    line [12, 16, 21, 22, 42, 64, 70, 72, 85, 90, 95, 99, 101, 103, 103]
```

2026-11-01 12 → 2026-12-06 103（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d5e018e31e28` · [字段定义](../../DATASET.md)*
