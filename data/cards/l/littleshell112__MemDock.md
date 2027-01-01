# littleshell112/MemDock

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/littleshell112/MemDock) · [官网](https://pypi.org/project/memdock/) · 个人维护 · 中文 README

**给 AI 编码客户端提供本地 Markdown 记忆的 MCP 服务器**

以 MCP 服务器形式为 AI 编码客户端提供本地优先的 Markdown 记忆层：仅暴露 mem_index/mem_read/mem_write 3 个工具，卡片按 L0/L1/L2 层级存为 UTF-8 Markdown，用内存 mtime 索引查询。支持 external/in_repo 两种存储模式，写入前经 11 条纯标准库凭据扫描规则与快照/软删除回收站；附带零后台进程的本地 Web 工作台供人工查阅编辑。唯一运行依赖为 mcp 包，无 Docker、无外部数据库、无独立 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅 3 个 MCP 工具（mem_index/mem_read/mem_write），唯一运行依赖 mcp>=2.4.0
- 写入前 11 条 fail-closed 凭据扫描规则 + base_version 锁 + 备份/软删除回收站
- 零后台守护的本地 Web 工作台（127.0.0.1 绑定、中英切换、人工编辑绕过 AI 只读开关）
- 为 WorkBuddy/Antigravity/Codex CLI 一键生成客户端配置，兼容 Claude Code/Cursor/Claude Desktop

## 适用场景

- 让编码 Agent 跨会话记住项目事实与待办
- 团队 Git 仓库中用 external 模式避免记忆文件污染 Git 历史
- 办公场景用预设 space 管理笔记、联系人与项目追踪
- 导入既有 Obsidian 等多源笔记并扫描泄露凭据

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Local-first Markdown memory for daily office &amp; dev work — built for WorkBuddy, Antigravity &amp; Codex with an 
> L63: - **Exactly 3 MCP tools** (`mem_index`, `mem_read`, `mem_write`) with standard MCP `ToolAnnotations` and handshake 
> L64: - **Single runtime dependency**: `mcp>=2.4.0,<3` (both MCP server and Local Web Workbench are pure Python standard 

## 星数曲线

```mermaid
xychart-beta
    title "littleshell112/MemDock 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 78
    line [5, 7, 22, 29, 51, 67, 72]
```

2026-12-25 5 → 2027-01-01 72（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9fcf7f135c9b` · [字段定义](../../DATASET.md)*
