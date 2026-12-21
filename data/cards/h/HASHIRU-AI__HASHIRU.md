# HASHIRU-AI/HASHIRU

⭐ 20 · Python · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/HASHIRU-AI/HASHIRU) · 个人维护

**预算感知的多智能体编排系统，按难度与成本动态雇佣子代理**

HASHIRU 是一个预算感知的多智能体系统：CEO 代理将请求拆分为子任务，雇佣 manager 与 worker 代理，每个雇佣从上级预算池中分配金额，本地 Ollama 代理还计入内存占用。雇佣按难度（easy/medium/hard）路由到本地或云端模型，云端大额支出前需用户批准。v2 基于 A2A 与 MCP 开放协议，每个代理为 A2A 服务、每个工具经 MCP 提供，HASHIRU 自身可作为 OpenAI 兼容模型、MCP 服务器和 A2A 代理被外部应用接入。默认模型无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CEO→manager→worker 分层雇佣结构，预算池逐级分配并在代码中强制执行
- 按任务难度路由模型，支持成功率驱动的降级与升级（默认最多 2 次）
- 三种对外接口：OpenAI 兼容 API、MCP 服务器、A2A 代理
- 云端大额雇佣/加载大模型的支出需用户批准，默认本地运行无需 API key

## 适用场景

- 在设定预算内让多代理系统自动拆解并完成复杂任务
- 把多代理系统作为 OpenAI 兼容模型接入 Open WebUI 等聊天应用
- 通过 Claude Code/Cursor 等宿主以 MCP 方式调用代理系统
- 在本地 Ollama 与云端 API 之间按隐私与成本自动分配任务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: HASHIRU is a budget-aware multi-agent system. A CEO agent splits your request into subtasks and hires
> L14: v2 (in development on `develop`) rebuilds HASHIRU on open protocols. Every agent is its own **A2A** service and
> L44: **As an OpenAI-compatible model.** `/v1/chat/completions` (streaming or not) and `/v1/models` serve one model,

## 星数曲线

```mermaid
xychart-beta
    title "HASHIRU-AI/HASHIRU 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `9984a81a7bb7` · [字段定义](../../DATASET.md)*
