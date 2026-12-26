# dhpradeep/aegis

⭐ 12 · Python · Apache-2.0 · 推送 2026-08-25 · [GitHub](https://github.com/dhpradeep/aegis) · 个人维护

**自托管服务器：把 Claude 订阅封装为多租户 agent API**

Aegis 是一个自托管 FastAPI 服务器，通过捆绑的 claude CLI 以订阅登录方式驱动 Claude Agent SDK，而非 API key 计费。在其上添加每租户 API key、RPM 限流与每日成本上限、隔离会话工作区、自主目标循环、MCP 服务器注册、OpenAI/Anthropic 兼容端点及管理控制台。提供 Docker Hub 一键运行、docker compose 源码构建与本地 Python 3.12+ 运行三种方式。README 注明 Anthropic 条款不建议将订阅转售给第三方，商用多租户需切换为 API key 计费。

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

- 多租户：租户 API key、按 key RPM 限流与每日成本上限
- OpenAI 兼容 /v1/chat/completions 与 Anthropic /v1/messages 端点，支持客户端工具调用
- 按会话 transcript 前缀恢复 SDK 会话，聚合 agent CLI 的多轮对话
- 自主目标循环由独立 LLM 评估器打分，直至成功或预算用尽

## 适用场景

- 让多个内部工具共享一个 Claude 订阅驱动的 agent 运行时
- 为 opencode、Claude Code 等 agent CLI 提供自托管推理端点
- 通过管理面板跟踪各租户 token 用量与 Claude 计划配额

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Aegis is a self-hostable server that exposes the Claude Agent SDK
> L11: OpenAI-compatible chat endpoint, and a full admin console on top of the SDK — so
> L39: - **OpenAI- and Anthropic-compatible** — drop-in `POST /v1/chat/completions` and `POST /v1/messages` with client-si

## 星数曲线

```mermaid
xychart-beta
    title "dhpradeep/aegis 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-02 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e2b936d6e51f` · [字段定义](../../DATASET.md)*
