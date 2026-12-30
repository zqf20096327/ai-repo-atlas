# ay-bh/chat-history

⭐ 17 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ay-bh/chat-history) · [官网](https://crates.io/crates/chat-history) · 个人维护

**CLI + agent skill：搜索/查看/导出 Claude Code 等 AI 编码工具的本地会话历史**

一个 Rust 编写的命令行工具（`ch`），读取本地存储的 AI 编码会话记录，支持列出、全文搜索、按角色/关键词查看、inspect 摘要、导出 JSON，以及 resume 重开会话。数据源覆盖 Claude Code、Codex、Cursor（CLI 与 IDE）、Grok Build desktop。附带可安装的 `history` skill，供编码 Agent 调用查询早期工作。通过 Cargo 安装，可从源码构建；搜索索引缓存在本地目录，提供缓存目录/禁用缓存的环境变量。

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

- 跨 4 类工具（Claude Code/Codex/Cursor/Grok Build desktop）统一搜索本地会话
- 捆绑 `history` skill，安装到 Claude Code/Codex/Cursor 的技能目录供 Agent 调用
- 按日期范围、项目路径、Git 分支过滤，支持 `--json` 供脚本使用
- resume 命令可在 Claude Code 或 Codex 中重开历史会话

## 适用场景

- 让编码 Agent 查找并总结之前项目会话做过什么
- 在终端按关键词搜索历史对话中的报错或决策记录
- 导出会话为 JSON 做归档或脚本处理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Search local conversations from Claude Code, OpenAI Codex, Cursor and Grok Build desktop. Run `ch` in your terminal 
> L9: Install the CLI and the bundled `history` skill. If you already have `ch`, run only `ch install-skill`.
> L20: |Claude Code|`/history`|`~/.claude/skills/history/SKILL.md`|

## 星数曲线

```mermaid
xychart-beta
    title "ay-bh/chat-history 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-10", "2026-12-30"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-01 15 → 2026-12-30 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e698b6cb413c` · [字段定义](../../DATASET.md)*
