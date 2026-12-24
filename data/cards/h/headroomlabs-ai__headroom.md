# headroomlabs-ai/headroom

⭐ 82,512 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/headroomlabs-ai/headroom) · [官网](https://docs.headroomlabs.ai/docs) · 组织维护

**面向 AI agent 的上下文压缩层：降低进入 LLM 的 token**

在 agent 读取内容与 LLM 之间插入压缩层：对工具输出、日志、RAG 片段、文件与对话历史先压缩再发送，宣称四类 agent 场景减少 21-57% 输入 token，重复 JSON/日志 90%+，压缩在本机运行。提供三种形态：Python/TS 库（compress 函数）、本地代理（零代码改动）、对 20+ 编码 agent 的一键 wrap；另有 MCP server、跨 agent 共享记忆、输出 token 削减（verbosity steering）与本地缓存原文按需取回的 CCR 机制。限制：散文类内容压缩幅度小。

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

- 库/代理/MCP server 三种接入形态，wrap 支持 20+ 编码 agent
- ContentRouter 按内容类型选择压缩器（JSON/代码/散文）
- CCR 机制：原文本地缓存，模型可调用 headroom_retrieve 取回全文
- GSM8K/TruthfulQA/SQuAD/BFCL 评测表与基准脚本随仓库提供

## 适用场景

- 给 Claude Code/Cursor 等编码 agent 降低上下文成本
- 在 LangChain 应用中压缩长工具输出与日志
- 通过本地代理给任意 OpenAI 兼容客户端套上压缩层

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L26: **Headroom** (`headroom-ai` on PyPI and npm) compresses everything your AI agent
> L75: - **Proxy** — `headroom proxy --port 8787`, zero code changes, any language.
> L76: - **Agent wrap** — `headroom wrap claude|codex|grok|copilot|cursor|aider|opencode|cline|continue|goose|openhands|op

## 星数曲线

```mermaid
xychart-beta
    title "headroomlabs-ai/headroom 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 80488 --> 82696
    line [80672, 80864, 80947, 81004, 81068, 81146, 81218, 81334, 81441, 81509, 81550, 81636, 81694, 81808, 81880, 81937, 81991, 82042, 82103, 82149, 82226, 82271, 82322, 82379, 82428, 82467, 82512]
```

2026-11-25 80,672 → 2026-12-24 82,512（+1,840）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0a034a922271` · [字段定义](../../DATASET.md)*
