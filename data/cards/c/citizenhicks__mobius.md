# citizenhicks/mobius

⭐ 620 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/citizenhicks/mobius) · [官网](https://mobius.thinkingsand.dev) · 个人维护

**给开发者的 Rust 编码 agent 运行时：框架+网关+客户端**

面向编码 agent 的前端中立 Rust 生态：mobius crate 提供 session、模型路由与工具循环，可嵌入自建 agent；mobius-gateway 以无头服务承载 agent、Bot、会话与定时任务；附终端客户端与原生 macOS 应用，多端通过配对码接入同一网关共享会话。命令在沙盒中运行（macOS Seatbelt / Linux Bubblewrap），Bot 具审批策略。内置多家 provider 与任意 OpenAI Responses API 端点；MCP 与 app connectors 尚不支持。Apache-2.0 许可，Rust 1.100+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 框架可嵌入：实现 Model/Middleware/协议 Op-Event 组装 agent
- 本地网关统一承载多客户端（终端/macOS/iPhone/iPad）配对与会话
- 内置 OpenAI、Anthropic、DeepSeek、Kimi、Mistral、OpenRouter 等 provider，支持任意 OpenAI Responses API 端点
- 沙盒执行（Seatbelt/Bubblewrap）与 Bot 审批策略

## 适用场景

- 在 Rust 中构建自己的编码 agent 或前端
- 在自己的机器上托管 agent 并从多设备接续同一对话
- 用 Bot 配置可复用的 agent 档案与定时任务

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  An open-source runtime for coding agents.
> L7:  A Rust framework, a gateway that runs your agents, a terminal client, and a native macOS app. Run it on your own ma
> L24: |`mobius`|`crates/mobius/`|The agent framework: one session and its model and tool loop, with pluggable models, san

## 星数曲线

```mermaid
xychart-beta
    title "citizenhicks/mobius 星数(近 22 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 458 --> 657
    line [474, 508, 523, 534, 546, 563, 594, 614, 624, 580, 607, 641, 640, 638, 632, 631, 629, 628, 626, 624, 622, 620]
```

2026-11-10 474 → 2026-12-05 620（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a5d4fc49ba69` · [字段定义](../../DATASET.md)*
