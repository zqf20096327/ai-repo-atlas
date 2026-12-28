# littleshell112/MemDock

⭐ 29 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/littleshell112/MemDock) · [官网](https://pypi.org/project/memdock/) · 个人维护 · 中文 README

**为 AI 编码代理提供本地 Markdown 记忆的 MCP 服务器**

MemDock 是一个 MCP 服务器与 CLI 工具，为 Claude Code、Cursor、Codex、Antigravity 等客户端提供本地优先的 Markdown 记忆存储：3 个 MCP 工具（mem_index/mem_read/mem_write），L0-L2 卡片结构，内存 mtime 索引，无需 Docker/向量库/LLM API key。内置 11 条写入前密钥扫描规则（fail-closed）、乐观锁、快照备份与软删除回收站。支持 external/in_repo 两种存储模式，可从 Notion、Obsidian 等多源导入，含个人 Hub 模式与人脉存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个 MCP 工具暴露 Markdown 记忆卡片（L0/L1/L2 分层）
- 写入前 11 条 fail-closed 密钥扫描规则，零回显
- 零基础设施：纯 Python 标准库 + 单一 mcp 依赖，无 Docker/向量库/LLM key
- 多源导入（Notion/Obsidian/markdown/json/CSV）与增量同步

## 适用场景

- 让 Claude Code / Cursor 在项目间保留持久化记忆
- 团队 Git 仓库中无污染地管理 AI 代理记忆
- 从 Obsidian / Notion 导入既有笔记作为代理记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Local-first Markdown memory for Claude Code, Cursor &amp; Codex — zero Docker, zero vector DB, zero Git pollution.
> L52: - **Exactly 3 MCP tools** (`mem_index`, `mem_read`, `mem_write`) with standard MCP `ToolAnnotations` and handshake 

## 星数曲线

```mermaid
xychart-beta
    title "littleshell112/MemDock 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3 --> 31
    line [5, 7, 22, 29]
```

2026-12-25 5 → 2026-12-28 29（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1127bf3f4edf` · [字段定义](../../DATASET.md)*
