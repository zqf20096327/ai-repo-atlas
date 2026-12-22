# christiandoxa/prodex

⭐ 64 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/christiandoxa/prodex) · [官网](https://github.com/christiandoxa/prodex/releases) · 个人维护

**给多账号 Codex/Claude Code 用户的配额轮换与多供应商封装网关**

prodex 是 Codex CLI 与 Claude Code 的封装器：在同一前端下管理多个 Codex 账号配置，配额耗尽前自动轮换符合条件的 profile，并通过临时 provider bridge 启动 Gemini、DeepSeek、Anthropic、Copilot、Kiro、本地 OpenAI 兼容端点等供应商。内置 `prodex gateway` 提供 OpenAI 兼容桥接路由，配额查询覆盖多类账号。定位为受限范围的 Codex 网关而非通用 LLM SDK；本身不含 Codex，需另行安装官方 Codex CLI（0.153.2+）。提供 macOS/Linux 与 Windows 安装脚本，npm 包仅含封装器与平台二进制。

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

- 多 Codex 账号 profile 管理与配额感知自动轮换
- 同一前端启动 Gemini/DeepSeek/Anthropic/Copilot/Kiro 等供应商
- OpenAI 兼容 provider bridge 网关（`prodex gateway`）
- 多供应商配额视图与请求前提交轮换（保留会话亲和性）

## 适用场景

- 多个 Codex 账号配额轮着用，不想手动切换登录
- 在 Codex CLI 前端里直接跑 DeepSeek、Gemini 等供应商
- 查看各供应商账号的剩余配额
- 本地 OpenAI 兼容服务接入 Codex 工作流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: `prodex` is a multi-account, multi-provider Codex wrapper with quota-aware profile routing.
> L39: ## Supported providers
> L82: - Prodex stays a scoped Codex gateway, not a general-purpose LLM SDK.

## 星数曲线

```mermaid
xychart-beta
    title "christiandoxa/prodex 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-22"]
    y-axis "stars" 60 --> 65
    line [61, 62, 63, 64, 64]
```

2026-11-23 61 → 2026-12-22 64（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8b5860f663d4` · [字段定义](../../DATASET.md)*
