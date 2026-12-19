# Stravia-AI/StraviaPlatform

⭐ 126 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Stravia-AI/StraviaPlatform) · [官网](https://www.stravia.cn/) · 组织维护 · 中文 README

**本地自托管的 AI 客户端统一网关与 agent 基础设施**

面向使用 AI 编码客户端或构建 agent 应用的开发者，提供单一本地监听端点：客户端保持 OpenAI/Anthropic/Gemini 原生协议接入，由平台完成协议转换、路由、故障转移、平台工具执行、访问控制、花费追踪与请求可观测性。核心以 Rust 编写，可作 Tauri 桌面应用或无头服务器二进制/容器运行；默认 SQLite，团队场景用 PostgreSQL+Redis。内建 461 条离线规则做出站凭证保护。声明非用户自定义 agent 或可视化工作流构建器。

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

- 单一本地端点（127.0.0.1:23471）统一接入 Claude Code、Codex CLI、Gemini CLI、OpenCode 等客户端
- 平台侧运行工具（文件/网页读取、Web 搜索、媒体理解与生成），可经 POST /mcp 或按 API Key 透明注入
- 461 条离线规则检测并替换出站密钥，回答与工具调用中端到端还原
- 模型厂商以 Wasm 插件形式运行，支持官方目录、第三方签名目录与离线导入

## 适用场景

- 多个 AI 编码 CLI 共用一个本地端点并自动路由/故障转移
- 集中管理 API Key 的模型绑定、RPM 与花费限额
- 在出站模型请求中保护本地凭证不外泄
- 查看每次模型调用、重试与工具执行的实时请求记录

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L23: Stravia is local, self-hostable **agent infrastructure** for developers using AI coding clients or building agent-p
> L36: - **Drop-in endpoint for AI coding clients** — Point Claude Code, Codex CLI, Gemini CLI, or OpenCode at `127.0.0.1:
> L104: Built-in and plugin-backed support for **OpenAI** *(incl. Codex OAuth)*, **Anthropic** *(API key; Claude Pro/Max s

## 星数曲线

```mermaid
xychart-beta
    title "Stravia-AI/StraviaPlatform 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11 --> 136
    line [21, 22, 42, 64, 70, 72, 85, 90, 95, 99, 101, 103, 107, 115, 117, 119, 120, 126, 126]
```

2026-11-20 21 → 2026-12-19 126（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `88d5ddbd8b1c` · [字段定义](../../DATASET.md)*
