# sozercan/vekil

⭐ 23 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sozercan/vekil) · 个人维护

**本地 AI 网关：统一 Anthropic/Gemini/OpenAI 接口接入多上游**

Go 编写的反向代理，把 Anthropic、Gemini 和 OpenAI 兼容 API 暴露在一个本地端点后，可零配置对接 GitHub Copilot，或通过 YAML 配置将指定模型路由到 Azure OpenAI、OpenAI Codex 及通用兼容上游。支持多供应商路由、有序故障转移、语义策略路由、流式与工具调用、token 缓存；另可一键启动 Claude Code、Codex CLI 等编码代理的临时代理会话。提供 Docker、二进制及 macOS 托盘应用（Homebrew cask）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个本地端点同时暴露 Anthropic Messages、Gemini、OpenAI Chat/Responses API
- 多供应商路由：schema v2 支持显式路由、有序故障转移与语义策略路由
- 一键启动 Claude Code/Codex CLI/Copilot CLI/Antigravity CLI 的临时代理会话
- 流式、工具调用、并行工具调用与认证/token 缓存

## 适用场景

- 用 GitHub Copilot 订阅驱动 Claude Code 而不改动客户端配置
- 将 Codex CLI 指向 Azure OpenAI 等其他上游
- 在代理层统一切换模型供应商，客户端无感知

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One local endpoint for Anthropic, Gemini, and OpenAI clients — backed by the provider of your choice.
> L7: Vekil is a Go reverse proxy that exposes Anthropic, Gemini, and OpenAI-compatible APIs behind one local endpoint. Ru
> L18: - **Multi-provider routing** across GitHub Copilot, Azure OpenAI, OpenAI Codex, and generic compatible providers; s

## 星数曲线

```mermaid
xychart-beta
    title "sozercan/vekil 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-09", "2026-12-12", "2026-12-25"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 23, 23]
```

2026-11-26 22 → 2026-12-25 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5d891f6930db` · [字段定义](../../DATASET.md)*
