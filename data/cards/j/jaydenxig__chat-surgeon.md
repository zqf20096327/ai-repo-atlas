# jaydenxig/chat-surgeon

⭐ 3 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jaydenxig/chat-surgeon) · [官网](https://github.com/jaydenxig/chat-surgeon#readme) · 个人维护 · 中文 README

**本地整理 Antigravity/Claude Code/Codex 对话历史与上下文的 MCP 工具**

本地优先的对话整理工具，以 MCP server、Antigravity 内嵌面板和本地 Web 面板三种形态运行。读取三个平台本地的会话文件（jsonl/sqlite），自动归类侧边栏标题清理、一次性问答归档、话题漂移检测，并可从长会话中抽取指定轮次生成带原始链接的干净续接会话，报告 token 节省。全程只读原始目录、写入仅限 ~/.chat-surgeon/，无 API key、无遥测，所有修改需用户确认。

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

- 读取本地 transcript.jsonl/sqlite，严格只读 ~/.claude/ 与 ~/.codex/
- 检测 A→B→A 话题漂移并生成带溯源链接的 clean fork
- 提供 4 个标准 MCP 工具（list_sessions/inspect_session/create_clean_fork/open_chat_surgeon）
- dist/ 预构建包，仅需 Node.js v18+，零 API key 本地运行

## 适用场景

- 清理 AI 编码助手侧边栏里堆积的一次性会话
- 长对话被中途岔题污染后，抽取相关轮次生成干净续接会话
- 跨 Antigravity、Claude Code、Codex 三个平台统一浏览与审计会话

## 场景标签

 · 领域:开发者工具/AI 会话管理

## 证据(README 行号)

> L10: **A local-first conversation organizer & context surgeon (MCP server + embedded UI + standalone web dashboard) for 
> L41: |**Claude Code**|`~/.claude/projects/*/*.jsonl`|**MCP tools** + Claude Code Skill + Local Web UI|`claude --resume <
> L105: - **`list_sessions`** — Read-only scan across `antigravity`, `claude-code`, `codex`, or `all`. Surfaces messy titl

## 星数曲线

```mermaid
xychart-beta
    title "jaydenxig/chat-surgeon 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `975e6d254cdb` · [字段定义](../../DATASET.md)*
