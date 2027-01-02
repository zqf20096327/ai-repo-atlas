# Solar-CV/cat-memory

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Solar-CV/cat-memory) · 个人维护 · 中文 README

**Antigravity 跨对话本地长期记忆插件，可经 MCP 与其他 Agent 共享**

为 Google Antigravity 提供跨对话长期记忆的本地插件：基于 SQLite FTS5（内置中文 Bigram 分词与英文词项索引）做中英文检索，通过 SessionStart/PreInvocation Hook 在新对话自动注入与按话题召回记忆，写入后原子同步生成可读的 memories.md；另附仅用标准库实现的零依赖 Stdio MCP Server，使 Codex、Claude Code 等客户端可共享同一记忆库。install.py 自动完成路径检测、配置生成与全链路自检。数据仅存本机，不上传云端。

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

- SQLite FTS5 中英文本地检索，内置中文 Bigram 分词，无需 jieba 或外部向量服务
- SessionStart/PreInvocation Hooks 实现新对话自动注入与按话题召回
- 零依赖 Stdio MCP Server，与 Codex 等本地客户端共享同一记忆库
- memories.md 可读 Markdown 原子同步镜像

## 适用场景

- 新开对话自动带上用户偏好、项目背景与历史决策
- 在 Antigravity 与 Codex 等本地 Agent 间共享同一份记忆库
- 本地化管理记忆数据，不上传第三方云服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: > 让 Google Antigravity 拥有类似 Gemini App 的**跨对话个人长期记忆**：平时聊天记住你的偏好、项目背景与重要决策，下一次新开空白对话自动“想起来”，无需手动 `@历史对话`；同时可通过标准 MC
> L35: - **零依赖 Stdio MCP Server**（`scripts/mcp_server.py`）
> L38: - **跨对话自动回忆 Hooks**（`hooks.json` + `scripts/hook_memory.py`）

## 星数曲线

```mermaid
xychart-beta
    title "Solar-CV/cat-memory 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `666499a7f160` · [字段定义](../../DATASET.md)*
