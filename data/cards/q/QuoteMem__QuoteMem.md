# QuoteMem/QuoteMem

⭐ 28 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 组织维护 · 中文 README

**为 AI 代理提供带引用溯源的本地长期记忆 MCP 服务器**

以本地 MCP 服务器形式为 Claude Code、Codex CLI、Cursor 等 AI 工具提供统一长期记忆：将对话转为短陈述并保存原文引用，事实变更保留旧版本，遗忘请求从检索中移除并记录防回归。提供 npm 与 PyPI 安装、Windows/macOS 桌面应用、记忆控制台与 HTTP API，支持多用户隔离与加密照片存储。默认使用 DashScope 密钥，可选本地嵌入运行。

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

- 每条记忆保存来源原话引用，可回溯到原始对话
- 事实更新保留历史版本，遗忘操作记录防再次出现
- 本地 MCP 服务器 + 桌面应用 + HTTP API 三种使用形式
- 保存前默认遮蔽密钥、邮箱与电话号码

## 适用场景

- 让多个 AI 编码工具共享同一份长期记忆
- 核验 AI 回答中记忆内容对应的原始出处
- 要求遗忘的事实不再出现在检索结果中

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: QuoteMem gives your tools one local, long-term memory. It keeps the exact
> L120: QuoteMem turns a conversation into short statements in English. It checks
> L162: Connect Claude Code, Codex CLI, Cursor, OpenCode, Gemini CLI, Cline, goose,

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-20"]
    y-axis "stars" 15 --> 33
    line [16, 24, 31, 32, 29, 28]
```

2026-12-03 16 → 2026-12-20 28（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d219b504bc4` · [字段定义](../../DATASET.md)*
