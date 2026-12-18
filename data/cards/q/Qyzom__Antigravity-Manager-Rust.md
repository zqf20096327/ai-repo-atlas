# Qyzom/Antigravity-Manager-Rust

⭐ 6 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Qyzom/Antigravity-Manager-Rust) · 个人维护

**为 AI 编码工具提供多账号配额管理的 API 网关**

AMR 是一个用 Rust 与 Slint 编写的 API 网关与多账号配额管理器，将 Antigravity OAuth 账号转换为 OpenAI、Anthropic、Gemini 原生、语音转写及 MCP 端点，供 Claude Code、Cursor、Cline、Roo Code 等客户端接入。核心机制包括配额感知的智能路由与会话粘性、BoringSSL TLS 指纹模拟、实时仪表盘与用量统计，提供 GUI 与 `--headless` CLI 两种运行方式。官方提供 Linux/Windows 预编译二进制（x86_64/ARM64），无 macOS 发布版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议端点：OpenAI/Anthropic/Gemini 原生/语音转写/MCP（`/mcp` 内嵌服务器）
- 多账号配额感知路由：KV-cache 会话粘性、冷却与紧急配额保护阈值
- BoringSSL TLS/HTTP2 指纹模拟（Chrome 134–136）与账号级连接池隔离
- Slint 原生 GUI 与 `--headless` 无界面守护进程两种运行模式

## 适用场景

- 为多个 AI 编码工具统一接入 Antigravity 账号并分担配额
- 通过兼容 OpenAI/Anthropic 协议的端点接入现有 SDK 或 CLI 工具
- 在仪表盘查看 5 小时与每周配额使用情况及最近重置时间
- 以无 GUI 守护进程方式部署为本地代理服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L33: - **Pure API Gateway & Quota Balancer:** AMR focuses solely on turning Antigravity OAuth accounts into clean, stand
> L40: - **OpenCode**, **Claude Code**, **Codex CLI**, **Gemini CLI**, **DeepSeek Harness**
> L45: ### 1. Multi-Protocol API Gateway

## 星数曲线

```mermaid
xychart-beta
    title "Qyzom/Antigravity-Manager-Rust 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-04 3 → 2026-12-18 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `217f1a584617` · [字段定义](../../DATASET.md)*
