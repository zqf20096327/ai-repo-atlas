# yuhxuiao/agy-acp-gateway

⭐ 41 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yuhxuiao/agy-acp-gateway) · 个人维护 · 中文 README

**把 Google AI 订阅转成 Anthropic/OpenAI/Gemini API 的 Go 网关**

单二进制 Go 网关，监听 :18890 提供 Anthropic、OpenAI、Gemini 三种标准 API，后端为官方 agy ACP 与 pi-ultra OAuth 两条隔离通道，让 Claude Code、Codex、Cursor 等编码客户端使用 Google AI Pro/Ultra 订阅额度。带 :18891 多账号 Web 控制台，支持账号池调度、代理区域校验、配额遥测、短请求三级治理与空闲 worker 休眠。提供 Docker Compose 与主机直跑两种部署方式，控制台界面标签为中文。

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

- 单二进制暴露 Anthropic/OpenAI/Gemini 三种标准 API（:18890）
- 多账号池与 quota-balanced/round-robin 等调度策略，含出口 IP 校验
- 默认运行未修改的官方 agy 二进制（AGY_UNPATCHED_OFFICIAL=true）
- 三级短请求治理：本地快路径/外部上游卸载/热会话串行

## 适用场景

- 让 Claude Code/Codex 等 CLI 走 Google AI 订阅额度而非按 API 计费
- 在 Web 控制台管理多个 Google AI Ultra 账号与配额
- 在 Linux 服务器上自托管统一 API 网关给多个编码客户端使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: agy-acp-gateway: Single-binary Go gateway for Google Antigravity CLI (agy) ACP and Google AI Ultra third-party OAuth
> L4:  One single-binary Go gateway exposing standard Anthropic , OpenAI , and Google Gemini APIs backed by two isolated o
> L28: Most coding agents lock you into either a single IDE or raw API billing. `agy-acp-gateway` runs on your laptop or L

## 星数曲线

```mermaid
xychart-beta
    title "yuhxuiao/agy-acp-gateway 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 43
    line [13, 15, 22, 26, 27, 29, 31, 32, 33, 34, 36, 37, 38, 39, 40, 41, 40, 41, 41]
```

2026-11-29 13 → 2026-12-28 41（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a830753a41fe` · [字段定义](../../DATASET.md)*
