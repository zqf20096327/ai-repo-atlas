# jango-blockchained/advanced-homeassistant-mcp

⭐ 58 · JavaScript · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/jango-blockchained/advanced-homeassistant-mcp) · [官网](https://jango-blockchained.github.io/advanced-homeassistant-mcp/) · 个人维护

**把 AI 助手接入 Home Assistant 的 MCP 服务器，提供 50+ 智能家居工具**

基于 Bun、TypeScript 与 fastmcp 构建的 MCP 服务器，通过 Model Context Protocol 将 Claude、GPT、Cursor、Copilot 等 AI 客户端接入 Home Assistant，暴露 50+ 工具覆盖灯光、温控、媒体、门锁、扫地机、自动化、历史查询、能耗分析等类别；支持 STDIO、HTTP+WS（含 JWT 认证与限流）、HTTP 三种传输方式。可选 Code Mode 以 QuickJS WASM 沙箱执行模型生成的 JavaScript 以减少工具 schema 传输；语音功能经 docker-compose.speech.yml 启用，依赖 wyoming-openwakeword 与 faster-whisper。需要 Home Assistant 实例与长期访问令牌。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 工具覆盖灯光、气候、媒体、门锁、自动化、能耗等类别
- 三种传输方式：STDIO、HTTP+WS（JWT 认证/限流）、HTTP
- 可选 Code Mode：QuickJS WASM 沙箱执行生成的 JavaScript
- 本地语音功能：wake word 检测与 faster-whisper 语音转文字

## 适用场景

- 通过 Claude Desktop 或 Cursor 用自然语言控制家中设备
- 远程 AI 主机经 HTTP+WS 连接 Home Assistant
- 在本地部署语音唤醒与语音命令控制智能家居

## 场景标签

 · 领域:智能家居/LLM 基础设施

## 证据(README 行号)

> L12: > **Talk to your house.** Your AI assistant (Claude, GPT, Cursor, Copilot) — connected to Home Assistant through th
> L94: Every command maps to one of **50+ tools** — lights, climate, media, locks, covers, fans, vacuums, alarms, scenes, 
> L178: Three transports, one codebase. Pick the one that fits your setup — all expose the same 50+ tools.

## 星数曲线

```mermaid
xychart-beta
    title "jango-blockchained/advanced-homeassistant-mcp 星数(近 2 点)"
    x-axis ["2026-10-30", "2026-12-02"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-10-30 58 → 2026-12-02 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `906a5b0a1822` · [字段定义](../../DATASET.md)*
