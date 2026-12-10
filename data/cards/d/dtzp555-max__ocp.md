# dtzp555-max/ocp

⭐ 149 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/dtzp555-max/ocp) · 个人维护

**把 Claude Pro/Max 订阅转成本地 OpenAI 兼容 API 的代理**

OCP 运行在 localhost:3456，将 OpenAI 兼容的 /v1/chat/completions 请求翻译为 claude CLI 的 stream-json 调用，从而让任意支持 OPENAI_BASE_URL 的工具复用既有 Claude Pro/Max 订阅。关键机制包括：LAN 多用户 per-key 令牌与配额（日/周/月）、可选的 per-key 隔离响应缓存（默认关闭）、SSE 心跳保活，以及以 ALIGNMENT.md 加 CI 工作流约束转发端点与 cli.js 对齐。安装依赖 Node.js 22.13+/git 与 Claude CLI，通过 git clone 后 node setup.mjs 完成，Windows 限制 TUI 模式与 ocp CLI。项目为单维护者、pre-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将订阅转成 OpenAI 兼容 API，无需单独 API key 与额外计费
- LAN 多用户 per-key 令牌、独立用量跟踪与日/周/月配额
- 可选 SHA-256 响应缓存（per-key 隔离 + singleflight 防击穿）
- ALIGNMENT.md + CI 拦截与 cli.js 不一致的端点变更

## 适用场景

- 在多个 IDE 和设备上复用一份 Claude 订阅
- 为家庭成员设备设置各自的每日请求配额
- 让 Cline/Aider/Continue.dev 等工具接入本地代理端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: OCP turns your Claude Pro/Max subscription into a standard OpenAI-compatible API on localhost. Any tool that speaks
> L34: - **`cli.js` alignment + CI guardrail.** LLM-assisted code drifts easily — it's tempting to invent plausible-lookin
> L163: OCP translates OpenAI-compatible `/v1/chat/completions` requests into `claude --output-format stream-json` CLI cal

## 星数曲线

```mermaid
xychart-beta
    title "dtzp555-max/ocp 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10"]
    y-axis "stars" 137 --> 150
    line [138, 139, 140, 141, 142, 143, 144, 145, 146, 148, 149, 149]
```

2026-11-11 138 → 2026-12-10 149（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `98f9e1f458db` · [字段定义](../../DATASET.md)*
