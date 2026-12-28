# dtzp555-max/ocp

⭐ 153 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dtzp555-max/ocp) · 个人维护

**把 Claude Pro/Max 订阅转成本地 OpenAI 兼容 API 的代理**

OCP 是一个本地代理服务：将 OpenAI 协议的 /v1/chat/completions 请求翻译为官方 claude CLI 的 stream-json 调用，从而让任何接受 OPENAI_BASE_URL 的 IDE 插件或客户端使用现有 Claude Pro/Max 订阅。提供 LAN 多用户密钥、按 key 的日/周/月配额、可选的按 key 隔离响应缓存（singleflight 防击穿）、长推理 SSE 心跳。设计上紧密对齐 cli.js 实际行为并有 CI 守护，不做协议扩展、不补丁二进制。Node.js 22.13+，Windows 有功能限制（无 TUI 模式与 ocp CLI）。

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

- LAN 多用户密钥，每设备独立 token、用量跟踪与一键吊销
- 按 key 的日/周/月请求配额与可选响应缓存
- cli.js 对齐契约（ALIGNMENT.md）+ CI 阻止臆造端点的 PR
- ocp-connect 一条命令自动配置客户端并探测 Cline/Cursor/Continue.dev/opencode

## 适用场景

- 让 Cline、Aider、Continue.dev 等 IDE 插件复用已有的 Claude 订阅
- 家庭/团队通过 LAN 共享一个订阅并按设备设配额
- 在 Pi/NAS/VPS 等无头设备上托管代理并管理密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: OCP turns your Claude Pro/Max subscription into a standard OpenAI-compatible API on localhost. Any tool that speaks
> L34: - **`cli.js` alignment + CI guardrail.** LLM-assisted code drifts easily — it's tempting to invent plausible-lookin
> L163: OCP translates OpenAI-compatible `/v1/chat/completions` requests into `claude --output-format stream-json` CLI cal

## 星数曲线

```mermaid
xychart-beta
    title "dtzp555-max/ocp 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 144 --> 154
    line [145, 146, 148, 149, 150, 151, 152, 153, 153]
```

2026-11-29 145 → 2026-12-28 153（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bef4f6e5a674` · [字段定义](../../DATASET.md)*
