# QuoteMem/QuoteMem

⭐ 58 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 个人维护

**为 AI agent 提供可溯源引用的本地长期记忆 MCP 服务器**

以本地 MCP 服务器形式为 Claude Code、Cursor 等多个 AI 工具提供共享长期记忆：每条记忆保留来源原文的字节区间引用，事实更新保留旧版本历史，遗忘采用墓碑机制并可预览删除计划。默认预设使用 DeepSeek 与 Qwen 模型，也支持任意 OpenAI 兼容服务，嵌入可本地运行。需 Node.js 20.3+ 与 uv；另提供 Windows/macOS 桌面应用与 Python HTTP 服务方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条记忆保留来源原话的精确引用（byte-range quote）
- 记忆带版本历史，更新后旧记忆保留并关联新条目
- 遗忘操作先展示计划，可跨工具同步
- 数据本地存储，默认掩码密钥、邮箱、电话后再发送

## 适用场景

- 让多个 AI 编码工具共享同一份个人长期记忆
- 要求 AI 记忆每条事实可回查原始出处
- 需要对被记住的内容执行可控遗忘

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14:  One local, long-term memory for Claude Code, Codex, Cursor and your other AI tools.
> L84:  Conversation, extraction with a byte-range quote, review against the nearby memories, memory with versions, then r
> L116: Claude Code · Codex CLI · Cursor · Gemini CLI · Cline · goose · OpenCode ·

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 62
    line [16, 24, 31, 32, 29, 28, 38, 43, 46, 58]
```

2026-12-03 16 → 2026-12-26 58（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `de41a5d1d922` · [字段定义](../../DATASET.md)*
