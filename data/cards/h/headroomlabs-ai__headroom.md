# headroomlabs-ai/headroom

⭐ 82,861 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/headroomlabs-ai/headroom) · [官网](https://docs.headroomlabs.ai/docs) · 组织维护

**为 AI agent 压缩工具输出与日志、降低 LLM 输入 token 的库/代理**

Headroom 在 agent 读取的内容（工具输出、日志、RAG 片段、文件、会话历史）送达 LLM 前进行压缩，提供 Python/TypeScript 库、本地代理与 MCP server 三种形态，另含跨 agent 共享记忆与输出端精简（verbosity steering）。压缩在本机运行，无需 API key，支持 HEADROOM_OFFLINE 离线模式；原始内容经 CCR 本地缓存可按需还原。README 自测四个 agent 场景节省 21–57% 输入 token，散文类内容节省很少；CLI 仅随 PyPI 包发布，npm 包为 SDK 库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 100,332 位贡献者
- 涨星:近 1 天 **+103**(自 20261016 起算)
- 安装:pypi 包 `headroom-ai` 月下载 292,636
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- compress(messages) 库内调用与 headroom proxy 代理（任意 OpenAI 兼容客户端可用）
- headroom wrap 一条命令包装 20+ 编码 agent，unwrap 可撤销
- CCR 机制：原文本地缓存，模型可调用 headroom_retrieve 取回全文
- 按内容类型选择压缩器（JSON/源码/散文）并标记会破坏 KV-cache 前缀的内容

## 适用场景

- 给 Claude Code/Codex 等 agent 降低上下文 token 消耗
- 应用内压缩 LangChain/LiteLLM 消息后再调用 LLM
- 通过 MCP 客户端使用 headroom_compress/retrieve
- 压缩 SRE 日志与重复 JSON 输出以节省成本

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L26: **Headroom** (`headroom-ai` on PyPI and npm) compresses everything your AI agent
> L74: - **Library** — `compress(messages)` in Python or TypeScript, inline in any app.
> L76: - **Agent wrap** — `headroom wrap claude|codex|grok|copilot|cursor|aider|opencode|cline|continue|goose|openhands|op

## 星数曲线

```mermaid
xychart-beta
    title "headroomlabs-ai/headroom 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 81299 --> 83003
    line [81441, 81509, 81550, 81636, 81694, 81808, 81880, 81937, 81991, 82042, 82103, 82149, 82226, 82271, 82322, 82379, 82428, 82467, 82512, 82548, 82589, 82626, 82665, 82752, 82819, 82861, 82861]
```

2026-12-04 81,441 → 2027-01-02 82,861（+1,420）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4442c4dbcb9f` · [字段定义](../../DATASET.md)*
