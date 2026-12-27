# QuoteMem/QuoteMem

⭐ 73 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 个人维护

**为 AI agent 提供可溯源本地长期记忆的 MCP 服务器**

以本地 MCP 服务器形式为 AI 编码工具和 agent 提供共享的长期记忆：每条记忆保存其来源的原文引用（byte-range quote），事实更新时保留旧版本并建立链接，遗忘操作以墓碑机制执行并可显示该事实仍被哪些记忆提及。数据存储在本机单一数据文件夹；默认预设接入 DeepSeek 与 Qwen（阿里云 Model Studio），也支持任何 OpenAI 兼容服务。提供 npm 安装的 CLI、Python HTTP 服务（quotemem serve）与 Windows/macOS 桌面应用，附带记忆可视化控制台。已知限制：遗忘并不完善，有时会反问或保留记忆。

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

- 每条记忆指向原文精确字节，可自行核对来源
- 事实变更保留旧版本并以链接标记历史
- 遗忘先展示计划，并报告该事实仍被提及的位置
- 多工具共享同一记忆存储，跨 agent 可回忆

## 适用场景

- 让 Claude Code、Cursor 等多个工具共享同一份长期记忆
- 需要核验记忆来自自己原话的场景
- 按人名或细节执行定向遗忘并查看影响范围
- 在手机上通过私有网络查看和管理记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14:  One local, long-term memory for Claude Code, Codex, Cursor and your other AI tools.
> L117: Claude Code · Codex CLI · Cursor · Gemini CLI · Cline · goose · OpenCode ·
> L119: Cherry Studio · any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 11 --> 78
    line [16, 24, 31, 32, 29, 28, 38, 43, 46, 58, 73]
```

2026-12-03 16 → 2026-12-27 73（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `46bb2ff50fea` · [字段定义](../../DATASET.md)*
