# christiandoxa/prodex

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/christiandoxa/prodex) · [官网](https://github.com/christiandoxa/prodex/releases) · 个人维护

**多账号多提供商的 Codex CLI 包装器：配额耗尽自动轮换**

prodex 是一个命令行包装层，让用户从单一前端管理多个 Codex 账号：按配额状态路由请求、在配额耗尽前自动轮换到合格 profile，并通过同一入口启动 Gemini、Claude、Copilot 等提供商（临时 provider bridge 或原生 CLI 路径）。附带的 OpenAI 兼容网关支持 Responses/Chat Completions 等路由，配额预检仅对 OpenAI/Codex 池生效。要求已安装 Codex CLI 0.153.2+，npm/Cargo 安装需另行安装官方 Codex CLI。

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

- 配额感知的 profile 路由与提交前自动轮换，保持会话亲和
- 支持 9 种提供商启动路径（OpenAI/Gemini/Claude/Copilot/Kiro/DeepSeek 等）
- OpenAI 兼容网关桥接 Responses、Chat Completions、Messages、embeddings 路由
- profile 凭据隔离，诊断中密钥脱敏

## 适用场景

- 拥有多个 Codex 账号，希望配额耗尽时自动切换
- 用同一 CLI 前端访问 Gemini/Claude/DeepSeek 等不同提供商
- 在本地运行 OpenAI 兼容服务并接入 prodex super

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e64dbb2b1647` · [字段定义](../../DATASET.md)*
