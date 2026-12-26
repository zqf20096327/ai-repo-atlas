# yuhxuiao/agy-acp-gateway

⭐ 40 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yuhxuiao/agy-acp-gateway) · 个人维护 · 中文 README

**把 Google AI Pro/Ultra 订阅转为 Anthropic/OpenAI/Gemini 标准 API 的 Go 网关**

单二进制 Go 网关，监听 :18890（AI API）与 :18891（Web 控制台），将未修改的官方 agy ACP 与 Google AI Ultra 第三方 OAuth 两条隔离通道转换成标准 Anthropic、OpenAI、Gemini API，供 Claude Code、Codex CLI、Cursor、Cline、Pi、OpenCode 等客户端按原工作流使用订阅额度。提供多账号池与配额调度（quota-balanced/round-robin 等）、代理与出口 IP 去重、工具调用经临时 MCP 桥驻留续接、三级管家请求治理与本地快速路径。控制台 UI 标签目前为中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Go 实现，内嵌管理 UI，静态编译支持 amd64/arm64 的 Linux 与 macOS
- 双隔离上游通道：官方未修改 agy ACP 与 pi-ultra OAuth，凭据/代理/工作池分离
- 多账号池配额调度与按账号代理绑定，429/503 流前恢复
- Anthropic/OpenAI/Gemini 三种标准 API 端点兼容主流编码客户端

## 适用场景

- 让 Claude Code/Codex/Cursor 等客户端走自己的 Google AI 订阅额度
- 在同一台服务器上管理多个 Google 账号并按配额调度
- 本地或 Linux 服务器自托管统一 API 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  One single-binary Go gateway exposing standard Anthropic , OpenAI , and Google Gemini APIs backed by two isolated o
> L28: Most coding agents lock you into either a single IDE or raw API billing. `agy-acp-gateway` runs on your laptop or L

## 星数曲线

```mermaid
xychart-beta
    title "yuhxuiao/agy-acp-gateway 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 10 --> 43
    line [12, 13, 15, 22, 26, 27, 29, 31, 32, 33, 34, 36, 37, 38, 39, 40, 41, 40, 40]
```

2026-11-27 12 → 2026-12-26 40（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b10fc881081e` · [字段定义](../../DATASET.md)*
