# 0xTaoZ/brain-recall

⭐ 40 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/0xTaoZ/brain-recall) · 个人维护 · 中文 README

**为编码代理提供本地共享记忆：检索历史会话原文代替重载**

面向使用 Claude Code、Codex、Gemini CLI、OpenCode、Cursor 等编码代理的开发者：把各代理已有的会话日志与记忆文件去密钥后逐字索引进 SQLite 全文库，代理通过 `brain-recall search` 或 MCP 检索原始片段并附 file:line 出处。零 LLM 调用、无网络、纯 Python 标准库实现；另设一层由人编辑、git 版本化的共享规则文件。不重写、不摘要历史；对已被工具输出等污染的日志做选择性跳过。提供 CLI 与 MCP server 两种形态。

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

- Raw-RAG：逐字索引原始会话，检索 <1ms、每次返回约 2,000 token
- 零 LLM 调用、无服务器、数据不出本机，Python 3.11+ 且无第三方依赖
- 入索引前移除密钥，支持按 domain 隔离与 forget 永久删除
- CLI + MCP server，多代理与团队成员共享同一索引与规则层

## 适用场景

- 让编码代理回答上次怎么修的问题而不用重载整个会话
- Claude Code 与 Codex 等多个代理共享同一份历史记忆
- 在工作电脑上安全地索引会话历史且数据不外发
- 把安装前已有的旧会话日志一并纳入检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **One memory framework for every coding agent, every model and every teammate.**
> L10: every new session starts blank. `brain-recall` turns everything your agents
> L72: |**brain-recall**|**the conversation, verbatim, redacted**|**Python standard library**|

## 星数曲线

```mermaid
xychart-beta
    title "0xTaoZ/brain-recall 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 42
    line [12, 37, 39, 40, 40]
```

2026-12-06 12 → 2027-01-02 40（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `65ee5f336c85` · [字段定义](../../DATASET.md)*
