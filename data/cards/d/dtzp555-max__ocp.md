# dtzp555-max/ocp

⭐ 154 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/dtzp555-max/ocp) · 个人维护

**把 Claude Pro/Max 订阅转为 OpenAI 兼容 API 的本地代理**

OCP 在 localhost:3456 将 OpenAI 兼容的 /v1/chat/completions 请求翻译为官方 claude CLI 的 stream-json 调用，从而让任意支持 OPENAI_BASE_URL 的工具（Cline、Aider、Continue.dev 等）使用已有订阅，无需单独 API key。关键机制：LAN 多用户 per-key 令牌与配额、可选 SHA-256 响应缓存（singleflight 防击穿）、长推理 SSE 心跳（opt-in）、以 ALIGNMENT.md 约束端点与 cli.js 对齐并用 CI 阻断漂移。限制：仅支持 Claude；Windows 不支持 TUI 模式与 ocp CLI；Anthropic 计费政策存在变动风险（README 中有说明）。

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

- LAN 多用户 per-key 鉴权、独立用量跟踪与每日/每周/每月配额
- 响应缓存按 key 隔离，singleflight 防并发击穿（默认关闭）
- 以 ci 强制对齐 cli.js 端点，阻止引入不存在的端点
- ocp-connect 一条命令自动配置客户端并检测已装 IDE 工具

## 适用场景

- 让多台设备上的 IDE 复用同一个 Claude 订阅
- 给家庭成员的设备分别设置每日请求配额
- 为长时推理场景保持 SSE 连接不被代理超时断开

## 场景标签

 · 领域:LLM 基础设施/API 代理

## 证据(README 行号)

> L11: OCP turns your Claude Pro/Max subscription into a standard OpenAI-compatible API on localhost. Any tool that speaks
> L163: OCP translates OpenAI-compatible `/v1/chat/completions` requests into `claude --output-format stream-json` CLI cal

## 星数曲线

```mermaid
xychart-beta
    title "dtzp555-max/ocp 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 144 --> 155
    line [145, 146, 148, 149, 150, 151, 152, 153, 154, 154]
```

2026-12-03 145 → 2027-01-01 154（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3b49c2f1c9ad` · [字段定义](../../DATASET.md)*
