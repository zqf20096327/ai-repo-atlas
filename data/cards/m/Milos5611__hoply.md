# Milos5611/hoply

⭐ 21 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Milos5611/hoply) · [官网](https://hoply.dev) · 个人维护

**macOS 菜单栏中枢：汇集多个 AI 编码 agent 的会话、用量与限额**

Hoply 是一款 macOS 菜单栏应用，通过 hooks、OpenTelemetry 与会话文件读取 Claude Code、Codex CLI、Copilot CLI、Antigravity CLI、Copilot in JetBrains、Qwen Code 的会话状态，按仓库分组展示，并将等待用户操作的会话置顶通知。它提供按项目/模型/日期的用量与 API 等价成本统计、Claude 与 Codex 计划限额进度、预算上限告警或拦截，以及本地模型服务器（Prometheus /metrics）的速度与请求监控。数据全部留在本机；应用本身免费，配套 iPhone 应用为付费独立产品。要求 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 hooks/OTel/会话文件聚合 6 种 agent 会话状态，按仓库分组并置顶待办会话
- 用量与 API 等价成本统计，支持项目/模型/日/agent 维度与每日/每月预算上限（可拦截工具调用）
- 读取 Claude 5 小时/周限额与 Codex 限额，给出 burn rate 与重置预测
- 监控 vLLM、llama.cpp、Ollama 等 OpenAI 兼容模型服务器，并提供只读 MCP 服务器供 agent 查询

## 适用场景

- 同时跑多个编码 agent，不想反复切终端查看进度
- 追踪每个项目/模型的 token 花费并设置预算上限
- 掌握 Claude/Codex 订阅限额的剩余量与重置时间
- 在手机上查看会话并批准 agent 的请求

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L3: **A Mac menu bar app that shows what your AI coding agents are doing, what they cost, and when they need you.**
> L96: - **Local model servers.** vLLM, tensorfold, llama.cpp, SGLang, TGI, Ollama, LM Studio and other OpenAI-compatible
> L105: - **An MCP server for your agents.** Claude Code, Codex CLI, Copilot CLI and Antigravity CLI can ask Hoply what

## 星数曲线

```mermaid
xychart-beta
    title "Milos5611/hoply 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-28 21 → 2026-12-27 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a2d9c3782d70` · [字段定义](../../DATASET.md)*
