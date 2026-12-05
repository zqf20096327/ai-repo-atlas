# christiandoxa/prodex

⭐ 63 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/christiandoxa/prodex) · [官网](https://github.com/christiandoxa/prodex/releases) · 个人维护

**为多账号 Codex CLI 用户提供配额轮换与多供应商接入的包装器**

Prodex 是 Codex CLI 的包装层与 OpenAI 兼容网关：管理多个持久化 profile，配额耗尽前在合规 profile 间自动轮换，并保持会话与创建它的 profile 绑定。通过统一前端启动 Codex/Super 模式对接 Gemini、Claude、Copilot、DeepSeek 等供应商；网关支持 Responses、Chat Completions、Messages 等路由。要求单独安装官方 Codex CLI（0.153.2+），提供 macOS/Linux/Windows 安装脚本。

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

- 配额感知的 profile 路由与提交前自动轮换，会话保持亲缘绑定
- OpenAI 兼容网关支持 Responses/Chat Completions/Messages/embeddings 路由
- 供应商矩阵覆盖 OpenAI、Gemini、Claude、Copilot、Kiro、DeepSeek、本地端点等
- 安装脚本基于 SHA256SUMS 校验并进行恶意软件扫描

## 适用场景

- 用多个 Codex 账号在配额耗尽时自动切换继续工作
- 不改前端地在 Codex CLI 中使用 Gemini/Claude/DeepSeek 等供应商
- 本地开发时把请求桥接到自建 OpenAI 兼容端点

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: `prodex` is a multi-account, multi-provider Codex wrapper with quota-aware profile routing.
> L61: `prodex gateway` starts the OpenAI-compatible provider bridge in the foreground. The listener defaults to loopback
> L81: - Prodex stays a scoped Codex gateway, not a general-purpose LLM SDK.

## 星数曲线

```mermaid
xychart-beta
    title "christiandoxa/prodex 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 60 --> 64
    line [61, 62, 63, 63]
```

2026-11-02 61 → 2026-12-05 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `298506436886` · [字段定义](../../DATASET.md)*
