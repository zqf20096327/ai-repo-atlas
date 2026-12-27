# QuoteMem/QuoteMem

⭐ 84 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 个人维护 · 中文 README

**给 AI agent 提供本地长期记忆的 MCP 服务器**

以本地 MCP 服务器形式为 Claude Code、Cursor 等多类 AI 客户端提供共享的长期记忆：每条记忆保留其来源的原话引用（byte-range quote），事实更新时旧版本保留为历史并链接新条目，遗忘采用 tombstone 机制且删除前先展示计划。提供 npm 全局安装与 quotemem setup 预设流程、Windows/macOS 桌面应用、Python HTTP 服务模式，另带可视化控制台、聊天记录导入（ChatGPT/Claude/Telegram 导出）与 Parallel City 等记忆可视化视图。默认预设使用 DeepSeek 与 Qwen，支持任意 OpenAI 兼容服务，README 明确说明遗忘功能存在不完美的情况。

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

- 每条记忆指向用户原话的字节级引用，可回溯核验
- 事实更新保留旧版本历史，遗忘走 tombstone 且先展示计划
- 一个本地记忆库被多个 MCP 客户端共享
- npm 桌面应用与 Python 服务（pip）三种安装形态

## 适用场景

- 让多个 AI 编码工具共享同一份长期记忆
- 需要在 AI 回答中核验事实出处原文的场景
- 希望对 agent 记忆做可控遗忘与历史追溯
- 导入既有 ChatGPT/Claude 聊天导出建立记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14:  One local, long-term memory for Claude Code, Codex, Cursor and your other AI tools.
> L88: - **The words behind every fact.** Each memory points to the exact bytes
> L185:  The default preset uses DeepSeek and Qwen on Alibaba Cloud Model Studio.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `235a19541eec` · [字段定义](../../DATASET.md)*
