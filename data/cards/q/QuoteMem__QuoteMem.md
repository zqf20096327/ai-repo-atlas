# QuoteMem/QuoteMem

⭐ 90 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 个人维护 · 中文 README

**给 AI agent 提供本地长期记忆的 MCP 服务器，保留原文引用**

以本地 MCP 服务器形式运行的长期记忆服务：每条记忆保存其来源消息的原文引用，更新时保留旧版本并标记为过去，遗忘操作在部分遗忘时会以 [withheld] 遮蔽原文。保存时先校验引用是否在源消息中存在，默认由模型复核近似判断且需两次判定一致才标记旧记忆。提供 npm/CLI、桌面应用（Windows/macOS）与 Python 服务三种形式，兼容任意 MCP 客户端；默认需自备阿里云 Model Studio 的 API key。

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

- 每条记忆保留来源原文引用并校验匹配
- 更新保留旧版本历史，遗忘可部分遮蔽原文
- 以本地 MCP 服务器形式与多种 CLI/编辑器客户端连接
- 提供 Windows/macOS 桌面应用，无需 Node.js 与终端

## 适用场景

- 让 Claude Code、Codex、Cursor 等多个工具共享同一份本地记忆
- 要求每条记忆可回溯到原始对话文字
- 按时间线与人物关系可视化浏览记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: With QuoteMem, Claude Code, Codex and Cursor share one memory on your
> L107: Install Node.js 20.3 or later and uv first.
> L138: QuoteMem also works with Codex CLI, Gemini CLI, Cline, goose, OpenCode,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e7150536464b` · [字段定义](../../DATASET.md)*
