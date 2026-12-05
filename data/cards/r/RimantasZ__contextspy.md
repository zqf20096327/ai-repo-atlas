# RimantasZ/contextspy

⭐ 101 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/RimantasZ/contextspy) · 个人维护

**为 LLM 与 AI 编码代理做上下文剖析、降低 token 成本的工具**

ContextSpy 是一个上下文窗口剖析器：通过 HTTPS 正向代理（云 API）或反向代理（本地模型）拦截发往 LLM 的请求，分析 prompt 组成并按 8 个类别（system prompt、工具定义、工具结果、文件内容、对话历史等）拆分输入 token，将结果存入本地 SQLite，并在本地 Web 仪表盘中可视化会话、热点、对话树与 token 变化。数据全部留在本机，不发送云端。定位为剖析/优化会话期使用，而非常驻监控；数据库 schema 尚在变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两种代理模式：云 API 正向代理与本地 LLM 反向代理
- 输入 token 按 8 类拆分并做热点分析
- 本地 SQLite 存储与 localhost 仪表盘，数据不出机器
- 支持识别 Copilot、Claude Code、Codex CLI、opencode、Cursor 等 agent

## 适用场景

- 排查 AI 编码代理会话为何缓慢或昂贵
- 定位上下文中占用 token 最多的内容块
- 优化 agent 会话以避免触达上下文窗口上限

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: ContextSpy is a context window profiler for large language models and common agentic AI coding tools.
> L78: ContextSpy starts an HTTPS proxy (or reverse proxy for locally hosted models) that captures
> L146: - **Two proxy modes** — forward proxy for supported cloud APIs (OpenAI, Anthropic, Azure OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "RimantasZ/contextspy 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 39 --> 106
    line [44, 45, 65, 67, 74, 75, 76, 90, 92, 94, 93, 95, 101, 101]
```

2026-11-02 44 → 2026-12-05 101（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `21da6d2449fd` · [字段定义](../../DATASET.md)*
