# christiandoxa/prodex

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/christiandoxa/prodex) · [官网](https://github.com/christiandoxa/prodex/releases) · 个人维护

**多账号多提供商的 Codex CLI 包装器与代理网关**

prodex 是 Codex CLI 的包装器与代理层：管理多个 Codex 配置文件（auth.json 隔离），在配额用尽时于提交请求前自动轮换到其他可用 profile；通过 `prodex s` 以临时 provider bridge 启动 Gemini、Anthropic、Copilot、DeepSeek、本地 OpenAI 兼容端点等非 OpenAI 后端；`prodex gateway` 提供本地 OpenAI 兼容桥接；附配额查询、Doctor 诊断与可选工具栈（RTK、Playwright MCP、Presidio）。本身不内置 Codex，需另装 Codex CLI 0.153.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配额感知的 profile 自动轮换（仅请求提交前轮换，保持会话亲和）
- 支持的提供商矩阵覆盖 OpenAI、Gemini、Anthropic、Copilot、Kiro、DeepSeek、本地端点等
- 本地 OpenAI 兼容网关，支持 Responses/Chat Completions/Messages/embeddings 路由
- 安装器带 SHA256 校验与发布资产恶意软件扫描

## 适用场景

- 单机管理多个 Codex 账号并在配额耗尽时自动切换
- 用 Codex/前端对接 Gemini、DeepSeek、Anthropic 等其他提供商
- 查询各账号/密钥的配额与余额状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: `prodex` is a multi-account, multi-provider Codex wrapper with quota-aware profile routing.
> L61: `prodex gateway` starts the OpenAI-compatible provider bridge in the foreground. The listener defaults to loopback
> L82: - Prodex stays a scoped Codex gateway, not a general-purpose LLM SDK.

## 星数曲线

```mermaid
xychart-beta
    title "christiandoxa/prodex 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-18"]
    y-axis "stars" 60 --> 65
    line [61, 62, 63, 64, 64]
```

2026-11-19 61 → 2026-12-18 64（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c4d20cb6ae5c` · [字段定义](../../DATASET.md)*
