# joohw/clovapi

⭐ 13 · Go · 推送 2026-12-31 · [GitHub](https://github.com/joohw/clovapi) · [官网](https://clovapi.com) · 个人维护 · 中文 README

**本地 AI API 网关 CLI 与面板，统一管理多供应商接入**

以 Go 编写的本地统一 AI API 网关与多供应商聚合管理器，将多家云供应商、Claude/Codex OAuth 订阅及本地模型聚合为单一本地入口。提供统一 OpenAI/Anthropic/Gemini Base URL、跨协议自动互转（支持 SSE 流式、tool calls、reasoning）、provider/model 精确路由与跨供应商故障转移。通过 npm 构建前端后运行核心二进制，带管理面板与纯 CLI 两种用法；README 未提供预编译安装包下载说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一本地入口聚合 OpenAI、Anthropic、Gemini、DeepSeek、Ollama 等多源
- 自动跨协议互转（OpenAI Chat/Responses、Anthropic Messages、Gemini）
- provider/model 精确路由与按优先级跨供应商故障转移
- 管理面板与纯 CLI 两种用法

## 适用场景

- 为多个 AI 客户端提供统一的本地 Base URL 接入点
- 在同一入口聚合多家供应商 API Key 与订阅
- 在客户端请求的协议格式间自动转换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 极简、轻量、高速的本地统一 AI API 网关与多供应商聚合管理器。
> L7: - **统一 OpenAI Base URL**：`http://127.0.0.1:27483/v1`（`/v1/models`、`/v1/chat/completions`、`/v1/responses`）
> L10: - **自动跨协议互转**：客户端按 OpenAI Chat、OpenAI Responses、Anthropic Messages 或 Gemini 格式任意发起请求，网关自动完成协议转换（支持 SSE 流式、tool call

## 星数曲线

```mermaid
xychart-beta
    title "joohw/clovapi 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a95f3dcb0d1b` · [字段定义](../../DATASET.md)*
