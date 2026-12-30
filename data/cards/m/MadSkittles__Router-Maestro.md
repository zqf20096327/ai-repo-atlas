# MadSkittles/Router-Maestro

⭐ 18 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/MadSkittles/Router-Maestro) · 个人维护

**本地/自托管模型网关：让多协议客户端访问 Copilot 等模型目录**

Router-Maestro 是一个本地或自托管部署的模型网关，将客户端协议与上游模型传输分离，使 Claude Code、Codex、Gemini CLI 及任意 OpenAI/Anthropic/Gemini 兼容客户端可访问 GitHub Copilot 全目录及 OpenAI、Anthropic、DeepSeek、自定义兼容提供商的模型。提供基于优先级的路由与自动回退、虚拟 Auto 模型（按任务分类选型）、模型别名、原生 web search、CLI 向导与回环 Web 门户配置、Prometheus 指标。需 Python 3.14 与 uv 安装，Copilot 模型需订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种入口协议经统一分发，跨协议时保留工具调用、流式与推理续接
- 虚拟 router-maestro 模型按 Fast/General/Coding/Deep Reasoning 分类或按优先级链路由
- 一次 Copilot OAuth 认证向多客户端暴露其实时模型目录
- CLI 向导与回环 Web 门户管理配置，Prometheus 指标与请求 ID 支持诊断

## 适用场景

- 让 Claude Code 使用仅提供 Responses API 的 GPT 模型
- 用一个 Copilot 订阅同时服务多个 AI 编码客户端
- 自托管环境中集中管理多提供商模型路由与回退
- 为团队统一配置各客户端的模型与上下文窗口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: Router-Maestro is a local or self-hosted model gateway. It separates the client
> L84: compatibility paths and failure recovery are explicit opt-ins. Routing selects

## 星数曲线

```mermaid
xychart-beta
    title "MadSkittles/Router-Maestro 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-01 18 → 2026-12-30 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e2f7c43b815e` · [字段定义](../../DATASET.md)*
