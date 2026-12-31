# QuoteMem/QuoteMem

⭐ 90 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 组织维护 · 中文 README

**AI agent 的本地长期记忆 MCP 服务器：每条记忆附原文引用**

以本地 MCP 服务器形式为 AI 编码工具提供跨工具共享的长期记忆库：保存记忆时校验引用原文至少匹配一次，更新时经模型复核将旧条目标记为过去并保留历史链接，遗忘操作需确认且部分遗忘保留其余内容。记忆存储在用户本机，默认发送文本前掩码敏感信息。需 Node.js 与 uv 或以桌面应用安装，默认使用阿里云模型服务的 DeepSeek 与 Qwen，亦支持 OpenAI 兼容端点与本地嵌入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条记忆保存其来源原文引用并校验匹配
- 更新保留旧版本历史，遗忘需确认且可部分遗忘
- 以 MCP 服务器接入 Claude Code、Cursor、Codex CLI 等多种工具
- 数据存本机，支持 ChatGPT/Claude/Telegram 导入

## 适用场景

- 让多个 AI 编码工具共享同一份长期记忆
- 需要记忆可溯源、可审计的 agent 工作流
- 从 ChatGPT 或 Claude 导入历史对话建立记忆库
- 在本地管理记忆的保存、合并与遗忘

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: With QuoteMem, Claude Code, Codex and Cursor share one memory on your
> L99: ## Quick start
> L194: The default preset uses DeepSeek for chat and review and Qwen for embeddings,

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 97
    line [16, 24, 31, 32, 29, 28, 38, 43, 46, 58, 73, 84, 90, 90]
```

2026-12-03 16 → 2026-12-31 90（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `14f8a3d25f4f` · [字段定义](../../DATASET.md)*
