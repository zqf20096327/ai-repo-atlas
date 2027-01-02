# littleshell112/MemDock

⭐ 92 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/littleshell112/MemDock) · [官网](https://pypi.org/project/memdock/) · 个人维护 · 中文 README

**为 AI 编码客户端提供本地 Markdown 共享记忆的 MCP 服务器**

以纯 UTF-8 Markdown 卡片存储记忆的本地 MCP 服务器，向 Claude Code、Cursor、Codex CLI、Antigravity、WorkBuddy 等客户端暴露 3 个工具（mem_index/mem_read/mem_write），多客户端共享同一记忆空间；写入前执行 11 条密钥规则拦截（fail-closed、零回显），带乐观锁、快照与回收站；仅依赖单个 Python 包，无 Docker、无外部数据库、无额外 LLM API key，定位个人与小团队的本地长期记忆，不面向向量 RAG 或云协作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个 MCP 工具跨 WorkBuddy、Antigravity、Codex、Claude Code、Cursor 共享记忆
- 11 条 fail-closed 密钥扫描规则，拦截写入且零回显
- external 存储模式不污染团队仓库 Git，配置隔离于 .git/info/exclude
- 按需启动的本地 Web Workbench（memdock ui）支持人工编辑

## 适用场景

- 多个 AI 编码客户端之间共享项目长期记忆
- 团队仓库中使用 AI 记忆但不提交个人笔记到 Git
- 把 Obsidian/Notion 导出导入为结构化记忆卡片并做增量同步

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Plain Markdown is just the baseline — MemDock gives Claude Code, Cursor, Codex, Antigravity &amp; WorkBuddy shared 
> L74: 1. **Zero infrastructure &amp; no vendor or model lock-in** — Plain UTF-8 Markdown cards (`L0` active status, `L1` 
> L110: MemDock exposes **exactly 3 MCP tools** (`mem_index`, `mem_read`, `mem_write`) with standard `ToolAnnotations` and

## 星数曲线

```mermaid
xychart-beta
    title "littleshell112/MemDock 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 78
    line [5, 7, 22, 29, 51, 67, 72, 72]
```

2026-12-25 5 → 2027-01-02 72（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9fd60151252e` · [字段定义](../../DATASET.md)*
